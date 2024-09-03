## List of configuration options

Table 1. List of most important configuration options and corresponding `Builder` API calls

| Config | Default value | Builder API | Description |
|--------|---------------|-------------|-------------|
|`cache.names`|"cache" | N/A |  List of all cache names, comma-separated|
|`cache.types`|"memory"| N/A | List of cache types, comma-separated|
|`data.root.dir`|"./data"| `.withDataRootDir(...)`| Data root directory, where cache data and snapshots are stored|
|`data.segment.size`| 4194304 | `.withCacheDataSegmentSize(...)`| Data segment size in bytes |
|`storage.size.max`| 1073741824 | `.withCacheMaximumSize(...)`| Maximum cache size (in bytes) |
|`scavenger.ratio.start`| 0.99 | `.withScavengerStartMemoryRatio(...)` | When to start GC (garbage collection) - size of the cache as a fraction of the maximum cache size |
|`scavenger.ratio.stop`| 0.9 | `.withScavengerStopMemoryRatio(...)` | When to stop GC (garbage collection) - size of the cache as a fraction of the maximum cache size |  
|`scavenger.dump.entry.below.min`| 0.1 | `.withScavengerDumpEntryBelowMin(...)` | Scavenger discards cached entry if its popularity is in this lower percentile - start value (minimum)|
|`scavenger.dump.entry.below.max`| 0.5 | `.withScavengerDumpEntryBelowMin(...)` | Scavenger discards cached entry if its popularity is in this lower percentile - stop value (maximum)|
|`scavenger.number.threads`| 1 | `.withScavengerNumberOfThreads(...)`|  Scavenger number of threads, increase this number if you have heavy writes |
|`popularity.number.ranks`| 8 | `.withNumberOfPopularityRanks(...)`| Number of popularity ranks (or bins to insert incoming writes to) |
|`active.dataset.ratio.min`| 0.9 | `.withMinimumActiveDatasetRatio(...)`| Minimum active data set ratio. When vacuum mode is on, this parameter controls the goal for a periodic vacuum process - minimum ratio of active to a total objects to keep |
|`admission.queue.size.ratio.start` | 0.5 |`.withAdmissionQueueStartSizeRatio(...)`| Admission Queue start size in fraction of a full cache size|
|`admission.queue.size.ratio.min` | 0.1 |`.withAdmissionQueueMinSizeRatio(...)`| Admission Queue minimum size in fraction of a full cache size|
|`admission.queue.size.ratio.max` | 0.5 |`.withAdmissionQueueMaxSizeRatio(...)`| Admission Queue maximum size in fraction of a full cache size|
|`promotion.queue.size.ratio.start` | 0.5 |`.withPromotionQueueStartSizeRatio(...)`| Promotion Queue start size in fraction of a full cache size|
|`promotion.queue.size.ratio.min` | 0.1 |`.withPromotionQueueMinSizeRatio(...)`| Promotion Queue minimum size in fraction of a full cache size|
|`promotion.queue.size.ratio.max` | 0.5 |`.withPromotionQueueMaxSizeRatio(...)`| Promotion Queue maximum size in fraction of a full cache size|
|`index.slots.power`| 16 | `.withStartIndexNumberOfSlotsPower(...)`| Initial size of the MemoryIndex hash table, i.e size= 2**valueOf('index.slots.power'). Default: 16 - 64K slots (2**16). To reduce objects collision probability keep this number close to the maximum for your application. Let us say, that you estimate for maximum number of objects in the cache is 100M. Your maximum size for the memory index hash table is 100M/200 = 0.5M and maximum value for this configuration option is log2(0.5M) ~ 20 |
|`victim.promotion.on.hit`| TRUE | `.withVictimCachePromoteOnHit(...)` | Promote item from victim cache on hit. This setting controls whether we allow objects to be inserted from a victim back to a parent cache |
|`victim.promotion.threshold`| 0.9 |`.withVictimCachePromotionThreshold(...)` | Victim cache promotion popularity threshold. Only objects which popularity is above 90% (default) will be promoted back to a parent cache | 
|`throughput.controller.impl`| NULL | `.withThroughputController(...)` | Cache throughput controller implementation class name (EXPERIMENTAL)| 
|`throughput.check.interval.sec`| 3600 | `.withThroughputCheckInterval(...)` | Cache write throughput check interval in seconds (EXPERIMENTAL)|
|`throughput.tolerance.limit`| 0.05 | `.withThroughputToleranceLimit(...)` | Throughput controller tolerance limit (EXPERIMENTAL)|
|`throughput.adjustment.steps`| 10 | `.withThrougputControllerNumberOfAdjustmentSteps(...)` | Throughput controller number of adjustment steps (EXPERIMENTAL)|
|`index.format.impl`| `com.carrotdata.cache.index.BaseIndexFormat` | `.withMainQueueIndexFormat(...)` |  Class name for the index format implementation. `BaseIndexFormat` costs 20 bytes of RAM per object. There are several formats to choose from whose RAM overhead ranges between 6 and 20 bytes, including formats with object expiration support. |
|`eviction.policy.impl`| `com.carrotdata.cache.eviction.SLRUEvictionPolicy`| `.withCacheEvictionPolicy(...)`| Class name for the cache eviction policy implementation |
|`admission.controller.impl` | NULL | `.withAdmissionController(...)` | Class name for the cache admission controller implementation (no default) |
|`promotion.controller.impl` | NULL | `.withPromotionController(...)` | Class name for the cache promotion controller implementation (no default) |
|`recycling.selector.impl` | `com.carrotdata.cache.controllers.MinAliveRecyclingSelector` | `.withRecyclingSelector(...)` | Class name for cache recycling controller implementation (used by Scavenger). Default implementation chooses data segments based on their proportion of an active objects - those with the smallest ones come first. Another good option - LRCRecyclingSelector - Least Recently Created |
|`data.writer.impl` | `com.carrotdata.cache.io.BaseDataWriter` | `.withDataWriter(...)`| Cache IoEngine data writer implementation class name (you can try `com.carrotdata.cache.io.BaseBatchDataWriter` - performance version of the `com.carrotdata.cache.io.BaseDataWriter`|
|`memory.data.reader.impl` | `com.carrotdata.cache.io.BaseMemoryDataReader` |`.withMemoryDataReader(...)` | Class name for the cache data reader implementation (Memory)|
|`file.data.reader.impl` | `com.carrotdata.cache.io.BaseFileDataReader` |`.withFileDataReader(...)` | Class name for the cache data reader implementation (File)|
|`block.writer.block.size=4096`| 4096 | `.withBlockWriterBlockSize(...)`| Block writer block size - used by `BaseBatchDataWriter`, performance version of `com.carrotdata.cache.io.BaseDataWriter`| 
|`expire.support.impl`| `com.carrotdata.cache.expire.ExpireSupportSecondsMinutes`| `.withExpireSupport(...)`| Cache expiration support implementation supports range 1 sec - ~ 16,384 (2^14) min, which is 273 h. Another option - `com.carrotdata.cache.expire.ExpireSupportSecondsMinutesHours`, which supports range 1s - ~ 8K hours (2^13)|
|`expire.bin.value.start` | 60 | `.withExpireStartBinValue(...)` | Used by [`ExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/ExpirationAwareAdmissionController.java) - smallest expiration time assigned to bin 0. All objects with expiration time less or equals to this value will be assigned `Rank 0` and put into `bin 0` |
|`expire.multiplier.value` | 2.0 | `.withExpireBinMultiplier(...)` | Used by [`ExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/ExpirationAwareAdmissionController.java) - bin value multiplier. If X - maximum expiration time supported by `bin k`, then X * `expire.multiplier.value` = maximum expiration time supported by `bin k+1` |
|`cache.wait.put.max.ms`| 20 | `.withCacheMaximumWaitTimeOnPut(...) | Maximum wait time on cache PUT operation in milliseconds |
|`compression.enabled` | FALSE | `.withCacheCompressionEnabled(...)` | Is compression enabled |
|`compression.block.size` | 4096 | `.withCacheCompressionBlockSize(...)`| The compression in `Carrot Cache` is block - based. This is the compression block size. The larger the block the better compression ratio, but decompression time increases. 4-8KB are good compromise between compression ratio and performance. |
|`compression.dictionary.size`| 65536 | `.withCacheCompressionDictionarySize(...)` | Dictionary size used by compression algorithm (`ZSTD`)|
|`compression.level`| 3 | `.withCacheCompressionLevel(...)` | Compression level. [-1, 22] for `ZSTD`|
|`compression.codec`| ZSTD | `.withCacheCompressionCodec(...)` | Compression codec, currently only `ZSTD` is supported|
|`compression.keys.enabled` | TRUE | `.withCacheCompressionKeysEnabled(...)` | Use keys to train dictionary |
|`save.on.shutdown`| FALSE | `.withCacheSaveOnShutdown(...)` | Save cache on shutdown - persistence |
|`estimated.avg.kv.size`| 10240 | `.withEstimatedAvgKeyValueSize(...)` | Estimated average key-value size in bytes. If you have good estimate for this value you can change it. This allows cache runtime to better adjust its parameters |
|`vacuum.cleaner.interval` | -1 | `.withVacuumCleanerInterval(...)` | Vacuum cleaner interval in seconds. -1 - disabled |
|`victim.evict.all` | FALSE | `.withVictimEvictAll(...)` | In a multi-tier configuration, will **all** evicted objects go to a victim cache |
|`jmx.metrics.domain.name`| `com.carrotdata.cache` | `.withJMXMetricsDomainName(...)` | JMX metrics domain name |

> Note: `Carrot Cache` supports unit sizes ( k - kilo, m - mega, g - giga, t - tera( in numeric properties, i.e you can specify `10m` instead of `10485760`
