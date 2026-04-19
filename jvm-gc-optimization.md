# JVM GC 调优分析与优化建议（recsys-feature-service）

## 一、原始配置

```
-Xms24g -Xmx24g -XX:MetaspaceSize=256M -XX:+UnlockExperimentalVMOptions
-XX:G1NewSizePercent=5 -XX:G1MaxNewSizePercent=25 -XX:+UseG1GC
-XX:ConcGCThreads=12 -XX:ParallelGCThreads=20 -XX:G1HeapWastePercent=5
-XX:G1HeapRegionSize=32m -XX:G1MixedGCCountTarget=8
-XX:MaxGCPauseMillis=50 -XX:+UseStringDeduplication
-Xlog:gc*,safepoint,gc+heap=debug,gc+ergo*=trace,gc+age=trace,gc+tlab=info,
      gc+remset*=info,gc+refine=debug,gc+promotion=trace,gc+marking=info,
      codecache+sweep*=trace,os+thread,gc+stringdedup=debug,gc+phases=trace,
      gc+humongous=trace,jit+compilation=info
  :file=/var/log/recsys-feature-service/gc.log
  :level,tags,time,uptime,pid:filesize=20971520,filecount=20
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/recsys-feature-service/recsys-feature-service-dump.hprof
-Djava.security.egd=file:/dev/./urandom
-XX:-UseBiasedLocking
-Dlog4j2.AsyncQueueFullPolicy=Discard -Dlog4j2.DiscardThreshold=FATAL
-javaagent:/opt/jars/transmittable-thread-local-2.12.1.jar
-javaagent:/opt/jars/aspectjweaver-1.8.9.jar
-XX:+AlwaysPreTouch
--add-opens ...
```

## 二、关键问题诊断

| # | 参数 | 问题 | 影响 |
|---|---|---|---|
| 1 | `MaxGCPauseMillis=50` | 24G 堆 + 50ms 目标过激进 | G1 会把 Young 区切得很小，YGC 频率飙升，吞吐下降 |
| 2 | `G1MaxNewSizePercent=25` | Young 区上限仅 6G | 推荐系统每请求短生命周期对象多，易过早晋升到 Old |
| 3 | `ConcGCThreads=12` | 相对 `ParallelGCThreads=20` 偏高（通常 1/4） | 并发标记阶段抢占业务 CPU，P99 抖动 |
| 4 | `-XX:-UseBiasedLocking` | JDK 15+ 已 deprecated，JDK 18 已移除 | 若跑在新 JDK，此标志无意义甚至告警 |
| 5 | `gc+ergo*=trace`、`gc+phases=trace`、`gc+humongous=trace`、`gc+promotion=trace`、`codecache+sweep*=trace` | 生产开 trace，日志量巨大 | 400MB 滚动可能只能保留几分钟，磁盘 I/O 压力大 |
| 6 | 未设 `MaxMetaspaceSize` | 仅设 `MetaspaceSize=256M`（触发 GC 阈值） | Metaspace 可无限增长，类加载泄漏时 OOM-Metaspace |
| 7 | 未设 `-XX:+ParallelRefProcEnabled` | 单线程处理 Reference 队列 | 含大量 WeakReference / Finalizer 时 Remark 阶段长 |
| 8 | 未设 `-XX:+DisableExplicitGC` | 第三方库 `System.gc()` 触发 Full GC | Netty 直接内存回收场景尤为常见 |
| 9 | `AlwaysPreTouch` + 24G | 启动耗时显著增加（单线程 memset） | 可叠加 `-XX:+UseParallelGCThreads`（JDK 14+ `-XX:+AlwaysPreTouchParallel`）并行化 |
| 10 | 无 OOM 行为保护 | 仅 dump，不退出 | 僵尸进程继续接流量，雪崩 |

## 三、优化后配置

```bash
# ===== 堆 & Metaspace =====
-Xms24g -Xmx24g
-XX:MetaspaceSize=256m
-XX:MaxMetaspaceSize=512m

# ===== G1 基础 =====
-XX:+UseG1GC
-XX:G1HeapRegionSize=32m
-XX:MaxGCPauseMillis=150          # 50 → 150，换取吞吐与更稳 P99
-XX:InitiatingHeapOccupancyPercent=45
-XX:G1HeapWastePercent=5
-XX:G1MixedGCCountTarget=8

# ===== Young / Old 比例 =====
-XX:G1NewSizePercent=30           # 5  → 30，推荐系统请求对象多
-XX:G1MaxNewSizePercent=60        # 25 → 60，减少过早晋升

# ===== GC 线程（按 20 vCPU 估算，可按实际核数调整）=====
-XX:ParallelGCThreads=20
-XX:ConcGCThreads=5               # 12 → 5，约为 Parallel 的 1/4

# ===== 通用优化 =====
-XX:+ParallelRefProcEnabled       # 并行处理 Reference
-XX:+DisableExplicitGC            # 屏蔽 System.gc()
-XX:+UseStringDeduplication
-XX:+AlwaysPreTouch               # 保留：预触发避免运行时缺页
# -XX:+UseNUMA                    # 多 NUMA 节点机器建议开启

# ===== OOM 保护 =====
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/recsys-feature-service/recsys-feature-service-dump.hprof
-XX:+ExitOnOutOfMemoryError       # OOM 后进程退出，交给 K8s/守护进程重启

# ===== GC 日志（降噪）=====
-Xlog:gc*=info,\
safepoint=info,\
gc+heap=debug,\
gc+ergo=debug,\
gc+age=debug,\
gc+phases=debug,\
gc+humongous=debug,\
gc+stringdedup=info,\
jit+compilation=info\
:file=/var/log/recsys-feature-service/gc.log\
:level,tags,time,uptime,pid\
:filesize=20971520,filecount=20

# ===== 其他 =====
-Djava.security.egd=file:/dev/./urandom
-Dlog4j2.AsyncQueueFullPolicy=Discard
-Dlog4j2.DiscardThreshold=FATAL
-javaagent:/opt/jars/transmittable-thread-local-2.12.1.jar
-javaagent:/opt/jars/aspectjweaver-1.8.9.jar

# JDK 15+ 下移除（已 deprecated）
# -XX:-UseBiasedLocking

# ===== 模块系统开放 =====
--add-opens java.base/java.lang=ALL-UNNAMED
--add-opens java.base/java.util=ALL-UNNAMED
--add-opens java.base/java.util.concurrent=ALL-UNNAMED
--add-opens java.base/java.nio=ALL-UNNAMED
--add-opens java.base/sun.nio.ch=ALL-UNNAMED
--add-opens java.base/java.lang.reflect=ALL-UNNAMED
--add-opens java.base/jdk.internal.reflect=ALL-UNNAMED
--add-exports java.base/jdk.internal.reflect=ALL-UNNAMED
--add-exports java.base/sun.reflect.generics.factory=ALL-UNNAMED
```

## 四、进一步方向

1. **JDK 17+ 可评估 ZGC/Shenandoah**：目标 <10ms 停顿、对堆大小几乎不敏感，24G 堆下比 G1 更稳。
   ```
   -XX:+UseZGC -XX:+ZGenerational   # JDK 21 分代 ZGC
   ```
2. **关注 humongous 对象**：`G1HeapRegionSize=32m` 下 >16MB 即 humongous。排查特征向量/批量请求体是否命中。
3. **CodeCache**：推荐系统 JIT 热点多，建议 `-XX:ReservedCodeCacheSize=512m -XX:+UseCodeCacheFlushing`。
4. **监控先行**：上线前后对比 YGC 频率、单次 YGC 耗时、Mixed GC 触发周期、晋升速率（`gc+promotion`）、`to-space exhausted` 次数。
5. **压测验证**：每次只调 1~2 个参数，避免交叉干扰。

## 五、预期收益

- YGC 频率下降 30%~50%（Young 区放大）
- 单次 YGC 停顿略升（50ms → 80~120ms 区间），但整体吞吐显著提升
- 并发标记期间 CPU 抢占降低（ConcGC 线程减半）
- GC 日志体积下降一个数量级，保留时间更长，便于事后分析
