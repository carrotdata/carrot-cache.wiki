# Table of contents

1. [Introduction](#Introduction)
2. [High Level Architecture](#Architecture)
3. [Cache](#Cache)
4. [IOEngine](#IOEngine)
5. [Data readers and writers](#DataReaderWriters)
6. [Memory Index](#MemoryIndex)
7. [Eviction Policy](#Eviction)
8. [Index Format](#IndexFormat)
9. [Data Segments](#DataSegments)
10. [Admission Controller](#AdmissionController)
11. [Promotion controller](#PromotionController)
12. [Throughput controller](#TputController)
13. [Expiration support](#Expiration)
13. [Scavenger - garbage collector](#Scavenger)
14. [Persistence](#Persistence)
15. [Compression](#Compression)
16. [True Data Tiering](#TrueDataTiering)
17. [Object Cache](#ObjectCache)

## Introduction
The `Carrot Cache` (`CC`) project is dedicated to revolutionizing data caching by offering a flexible framework that allows users to build custom caching solutions with ease. At its core, `CC` is a 100% Java-based solution that leverages off-heap memory to significantly reduce the impact on Java garbage collection (GC), ensuring optimal performance even under heavy loads. 

Designed as a powerful Java library, `Carrot Cache` provides developers with advanced caching capabilities right out of the box. Unlike other widely-used Java caches like Caffeine or Guava Cache, `CC` stands out for its exceptional scalability—capable of handling billions of objects—along with innovative features such as real-time data compression and multi-level caching configurations. These configurations include hybrid caching, which spans from RAM to SSD, and tandem caching that combines RAM with compressed RAM for enhanced efficiency.

Moreover, `Carrot Cache` is not just a standalone library; it serves as the backbone of our Memcached-compatible caching server, [`Memcarrot`](https://github.com/carrotdata/memcarrot). By integrating `CC`, `Memcarrot` offers a cutting-edge solution for developers looking to implement scalable, efficient, and highly customizable caching strategies in their applications.

With its robust architecture and innovative features, `Carrot Cache` is poised to set new standards in the world of data caching, making it an indispensable tool for developers focused on performance and scalability.

---
## High Level Architecture <a name="Architecture"></a>

![Carrot Cache High Level Architecture](https://github.com/carrotdata/carrot-cache/blob/main/assets/CarrotCache.png)

Picture 1. High level architecture (Hybrid, L1 -> L2, L2 level is shown)

## Cache

Class: [`com.carrotdata.cache.Cache`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/Cache.java)

The top-level entry point for `Carrot Cache` provides API access to the cache with methods such as `get(key)`, `put(key, value)`, and many others. Instances of this class are typically created using the [`Builder`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/Builder.java) helper. For usage examples, refer to the [Quick Start](https://github.com/carrotdata/carrot-cache/wiki/Quick-start) section.

The cache delegates all actual data operations to an instance of [`IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/io/IOEngine.java), manages garbage collection via the [`Scavenger`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/Scavenger.java), and controls optional controllers such as [`Throughput`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/ThroughputController.java), [`Admission`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/AdmissionController.java), and [`Promotion`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/PromotionController.java). These controllers are optional and disabled by default. When creating a new instance of a cache, there are several configuration parameters you’ll need to set, including the cache’s maximum size, data segment size (optional), and cache type (memory or file). These parameters are crucial as they determine the overall capacity, performance, and storage medium of your cache. Properly configuring these settings ensures that the cache operates efficiently and meets the specific needs of your application. Additionally, you may want to adjust other optional settings, such as enabling compression or persistence, to further optimize the cache for your use case.

### Configuration <a name="CacheConf"></a>

- **Config file**

```bash
#
# List of all caches logical names, comma-separated
#
cache.names=L2

#
# Caches types ('memory', 'file' only supported), comma-separated
#
cache.types=file

# 
#  Cache root directory - where to save cached data and snapshot
#
root.dir.path=./data

#   
# Data segment size 
# Default is 4MB (Memory)
data.segment.size=4m

# 
# Maximum storage limit to use for cache 
# Default - 1GB
storage.size.max=1g

#
# Class name for cache admission controller implementation (no default)
#
L2.admission.controller.impl=AQBasedExpirationAwareAdmissionController

#
# Class name for cache promotion controller implementation (no default)
# No promotion controller because L2 is a single level cache
#
#promotion.controller.impl=

#
# Class name for cache throughput controller implementation (no default)
#
L2.throughput.controller.impl=com.carrotdata.cache.controllers.BaseThroughputController
```

- **Java API**

```java
Builder b = new Builder("L2");

b.withCacheRootDir("./data").
b.withCacheDataSegmentSize(5_000_000).
b.withCacheMaximumSize(5_000_000_000)
b.withAdmissionController(com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionContrller.class.hgetName()).
b.withThroughputController(com.carrotdata.cache.controllers.BaseThroughputContrller.class.hgetName()).

// Set more configuration
...
Cache c = b.buildDiskCache();
```

## IOEngine
Class: [`com.carrotdata.cache.io.IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/IOEngine.java)

[`IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/IOEngine.java) manages data access operations such as reading and writing. The actual read and write processes are handled by [`DataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataReader.java) and [`DataWriter`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataWriter.java), respectively. These components are pluggable, allowing for custom implementations to support functionalities like data compression/decompression and encryption.

`Carrot Cache` offers two `IOEngine` implementations: [`OffheapIOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/OffheapIOEngine.java) for memory-based caches and [`FileIOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/FileIOEngine.java) for disk-based caches.

## Data readers and writers <a name="DataReaderWriters"></a>
Interface: [`com.carrotdata.cache.io.DataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataReader.java)
Interface: [`com.carrotdata.cache.io.DataWriter`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataWriter.java)

Carrot Cache offers several implementations of readers and writers for both compressed and uncompressed caches. Typically, you do not need to configure these manually. By default, compression is disabled, and the following set of readers and writers is used: [`BaseMemoryDataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/BaseMemoryDataReader.java), [`BaseFileDataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/BaseFileDataReader.java), and [`BaseDataWriter`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/BaseDataWriter.java).

When compression is enabled, their compression-aware counterparts are activated: [`CompressedBlockMemoryDataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/io/CompressedBlockMemoryDataReader.java), [`CompressedBlockFileDataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/io/CompressedBlockFileDataReader.java), and [`CompressedBlockBatchDataWriter`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/io/CompressedBlockBatchDataWriter.java). 

The abstraction of readers and writers allows for the addition of new functionalities to the existing solution, such as encryption support. The only configuration option you will likely need to adjust is the block size when compression is enabled, as it operates on a block-based system.

### Configuration <a name="ReaderWriterConf"></a>

- **Config file**
```bash
#
# Class name for cache data writer implementation - do not change it if not sure
#
L2.data.writer.impl=com.carrotdata.cache.io.BaseDataWriter
  
#
# Class name for cache data reader implementation (Memory) - do not change it if not sure
#
L2.memory.data.reader.impl=com.carrotdata.cache.io.BaseMemoryDataReader
  
#
# Class name for cache data reader implementation (File) - do not change it if not sure
#
L2.file.data.reader.impl=com.carrotdata.cache.io.BaseFileDataReader

```

- **Java API**
```java
Builder b = new Builder("L2");
b.withDataWriter(com.carrotdata.cache.io.BaseDataWriter.class.getName()).
b.withMemoryDataReader(com.carrotdata.cache.io.BaseMemoryDataReader.class.getName()).
b.withFileDataReader(com.carrotdata.cache.io.BaseFileDataReader.class.getName()).

// Set more configuration
...
Cache c = b.buildDiskCache();
```

## Memory Index <a name="MemoryIndex"></a>

Class: [`com.carrotdata.cache.index.MemoryIndex`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/index/MemoryIndex.java)

`MemoryIndex` serves as the address book of the cache, providing the physical location of cached objects, whether they reside in memory or on disk. It is a custom implementation of the `Map` data structure, designed to support **incremental rehashing**, which keeps all data off the Java heap, and **minimizes** random memory accesses. To write and read object location information, `MemoryIndex` uses a pluggable instance of the `IndexFormat` implementation. Several `IndexFormat` implementations are available, ranging in size from 6 to 20 bytes. The size of `IndexFormat` indicates the number of bytes required to store a cached object's location within the `MemoryIndex`.
> **Note:** `MemoryIndex` does not store object keys, only the hashes of keys. This design may result in hash collisions—a rare situation where a new key overwrites an existing one in the index. If your application is sensitive to these collisions, consider using an `IndexFormat` that supports larger hashes.

`MemoryIndex` also employs an [`EvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/eviction/EvictionPolicy.java) implementation to manage data eviction. Like other components, `EvictionPolicy` is pluggable, allowing for custom policies to be implemented as needed.

## Eviction policy <a name="Eviction"></a>

Wikipedia: [`Cache replacement policies`](https://en.wikipedia.org/wiki/Cache_replacement_policies).

Interface: [`com.carrotdata.cache.eviction.EvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/eviction/EvictionPolicy.java).

Eviction is the process of removing stale or unpopular items from a cache to make room for new data. The eviction policy is a pluggable component, allowing users to provide their own implementations, which must implement [`EvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/eviction/EvictionPolicy.java). Alternatively, users can choose from one of the provided policies: [`SLRUEvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/eviction/SLRUEvictionPolicy.java) (default), [`LRUEvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/eviction/LRUEvictionPolicy.java), or [`FIFOEvictionPolicy`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/eviction/FIFOEvictionPolicy.java).

The `SLRUEvictionPolicy` (Segmented LRU) is the default policy and is likely sufficient for most use cases. It is a scan-resistant policy that generally performs better than `LRUEvictionPolicy` or `FIFOEvictionPolicy` for a wide range of workloads. The `FIFOEvictionPolicy` (First-In-First-Out) is particularly suitable for large disk-based caches, with its major advantage being the minimization of overall write load on SSDs.

### Configuration <a name="EvictionConf"></a>

- **Config file**
```bash
# For all caches
eviction.policy.impl=com.carrotdata.cache.eviction.SLRUEvictionPolicy
# This overrides the eviction policy for cache with a logical name 'L2' 
L2.eviction.policy.impl=com.carrotdata.cache.eviction.FIFOEvictionPolicy

#
# Initial size of the MemoryIndex hash table, i.e size= 2**valueOf('index.slots.power')
# Default: 16 - 64K slots (2**16). To reduce objects collision probability keep this 
# number close to the maximum for your application. Let us say, that you estimate for 
# maximum number of objects in the cache is 100M. Your maximum size for the memory index
# hash table is 100M/200 = 0.5M and maximum value for this configuration option is log2(0.5M) ~ 20
# 
index.slots.power=18

```

- **Java API**
```java
Builder b = new Builder("L2");
b.withCacheEvictionPolicy(com.carrotdata.cache.eviction.FIFOEvictionPolicy.class.getName()).
b.withStartIndexNumberOfSlotsPower(18)
// Set more configuration
...
Cache c = b.buildDiskCache();
```
## Index Format <a name="IndexFormat"></a>

Interface: [`com.carrotdata.cache.index.IndexFormat`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/index/IndexFormat.java).


`IndexFormat` is a pluggable component, with several formats available out of the box. You can explore these in the [`com.carrotdata.cache.index`](https://github.com/carrotdata/carrot-cache/tree/main/src/main/java/com/carrotdata/cache/index) package. For each cached object, `IndexFormat` allocates memory (8 to 20 bytes, depending on the format type) to store the following: Data Segment ID (2 bytes), location offset (4 bytes), size (optional), object’s key hash (ranging from 2 to 8 bytes), and expiration time (2 bytes). Despite being only 2 bytes, the clever design allows tracking expiration times between 1 second and approximately 500 hours, with high accuracy (< 0.01%).

We recommend using the [`SubCompactBaseNoSizeWithExpireIndexFormat`](https://github.com/carrotdata/carrot-cache/tree/main/src/main/java/com/carrotdata/cache/index/SubCompactBaseNoSizeWithExpireIndexFormat.java). This format uses only 12 bytes per cached object, including expiration support, and offers good protection against hash collisions.

### Configuration <a name="DataSegmentsConf"></a>

- **Config file**
```bash
#####################    Plug-able API     
#
# Class name for main queue index format implementation
# BaseIndexFormat costs 20 bytes of RAM per object
# There are several formats to choose from whose RAM overhead ranges between 6 and 20 bytes
#
index.format.impl=com.carrotdata.cache.index.BaseIndexFormat
# For cache 'L1' overrides default value
L1.index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat

```

- **Java API**
```java
Builder b = new Builder("L1");
b.withMainQueueIndexFormat(com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat.class.getName())
// Set more configuration
...
Cache c = b.buildMemoryCache();
```

## Data segments <a name="DataSegments"></a>

Data segments are the storage locations for cached objects, and they can be located either in memory or on disk. The size of a data segment is configurable, making it one of the few parameters you may need to adjust based on your caching needs. The maximum size for a data segment is 2GB, with the default size set at 4MB. The size of a data segment essentially determines the maximum object size that the cache can store. For more detailed information, please refer to the [Configuration Guide](https://github.com/carrotdata/carrot-cache/wiki/Configuration-guide).

### Configuration <a name="DataSegmentsConf"></a>

- **Config file**
```bash
# 
# Default for all caches  
# Data segment size 
data.segment.size=4m
# For cache 'L2'
L2.data.segment.size=10m

```

- **Java API**
```java
Builder b = new Builder("L2");
b.withCacheDataSegmentSize(10_000_000)
// Set more configuration
...
Cache c = b.buildDiskCache();
```

> **Note:** The maximum number of data segments in a cache is 32K, which allows for a maximum cache size of 64TB (32K * 2GB). When sizing your cache, be sure to adjust the segment size accordingly to optimize for your specific storage requirements.


## Admission controller <a name="AdmissionController"></a>

Interface: [`com.carrotdata.cache.controllers.AdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AdmissionController.java). 

Admission controller decides which object is worth admitting to a cache. It is disabled by default. Properly designed controller can reduced write load to a cache, which can be very important feature for SSD-based caches to increase their life span. `Carrot Cache` provides three implementations:

[`AQBasedAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AQBasedAdmissionController.java) - provides waiting queue, where incoming object's fingerprints (8 bytes) are stored. If new object fingerprint is already in this queue its fingerprint is deleted from a queue and object is admitted to a cache, otherwise controller calculate its fingerprint (key's 8 - bytes hash) and puts it into a waiting queue. Queue is FIFO. `ThrougputController` if defined, will control `AdmissionController` to minimize overall cache write rate (again, this is especially helpful for disk-based caches)

### Configuration <a name="ACConf1"></a>

- **Config file**

```bash
#
# Class name for cache admission controller implementation (no default)
#
admission.controller.impl=com.carrotdata.cache.controllers.AQBasedAdmissionController

#
# Admission Queue start size in fraction of a full cache size
#
admission.queue.size.ratio.start=0.5

# 
# Admission Queue minimum size in fraction of a full cache size
#
admission.queue.size.ratio.min=0.1

# 
# Admission Queue maximum size in fraction of a full cache size
#
admission.queue.size.ratio.max=0.5
```

- **Java API**
```java
Builder b = new Builder("L2");
b.withAdmissionController(com.carrotdata.cache.controllers.AQBasedAdmissionController.class.getName()).
.withAdmissionQueueMinSizeRatio(0.1)
.withAdmissionQueueMaxSizeRatio(0.5)
.withAdmissionQueueStartSizeRatio(0.5)

// Set more configuration
...
Cache c = b.buildDiskCache();
```
 
[`ExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/ExpirationAwareAdmissionController.java) - 
This controller admits every object but adjusts its rank based on the object's TTL (Time-to-Live). Incoming objects are grouped by their TTL and stored together in the same data segments, sharing the same rank. This approach is beneficial during garbage collection, as each data segment contains objects with similar TTLs, meaning they expire around the same time. As a result, entire data segments can be discarded based solely on their maximum expiration time.

### Configuration <a name="ACConf2"></a>

- **Config file**

```bash
#
# Class name for cache admission controller implementation (no default)
#
admission.controller.impl=com.carrotdata.cache.controllers.ExpirationAwareAdmissionController

#
# Number of popularity ranks (or bins to insert incoming writes to)
#
popularity.number.ranks=8

#
# For expiration based admission controller - minimum expiration time supported in seconds
# Objects with TTL less or equals to this value will have the lowest rank - 0
expire.bin.value.start=60
  
#
# For expiration  based admission controller - bin value multiplier (real number)
# Every next rank will have maximum TTL equals to value(`expire.multiplier.value`) * TTL(n-1),
# where TTL(n-1) is the maximum TTL of rank (n-1)
# Example:
# number of popularity ranks = 8
# rank 0 = 1m (1 minute), rank 1 = 2m, rank 2 = 4m, rank 3 = 8m, rank 4 = 16m, rank 5 = 32m, rank 6 = 64m, rank 7 = 128m
# If object's TTL = 15 m it will assigned rank 4 (8 - 16 range)
# All objects with TTL <= 1m will be assigned rank 0
# All objects with TTL >= 128m will be assigned rank 7
#
expire.multiplier.value=2

```

- **Java API**
```java
Builder b = new Builder("L1");
b.withAdmissionController(com.carrotdata.cache.controllers.ExpirationAwareAdmissionController.class.getName()).
.withExpireStartBinValue(120)
.withExpireBinMultiplier(1.5)
.withNumberOfPopularityRanks(10)

// Set more configuration
...
Cache c = b.buildMemoryCache();
```

[`AQBasedExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AQBasedExpirationAwareAdmissionController.java) - 
This controller combines features of `AQBasedAdmissionController` and `ExpirationAwareAdmissionController` and can be recommended for disk-based caches.

### Configuration <a name="ACConf3"></a>

- **Config file**

```bash
#
# Class name for cache admission controller implementation (no default)
#
L2.admission.controller.impl=com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionController
#
# Admission Queue start size in fraction of a full cache size
#
L2.admission.queue.size.ratio.start=0.5

# 
# Admission Queue minimum size in fraction of a full cache size
#
L2.admission.queue.size.ratio.min=0.1

# 
# Admission Queue maximum size in fraction of a full cache size
#
L2.admission.queue.size.ratio.max=0.5
#
# Number of popularity ranks (or bins to insert incoming writes to)
#
L2.popularity.number.ranks=8

#
# For expiration based admission controller - minimum expiration time supported in seconds
# Objects with TTL less or equals to this value will have the lowest rank - 0
L2.expire.bin.value.start=60
  
#
# For expiration  based admission controller - bin value multiplier (real number)
# Every next rank will have maximum TTL equals to value(`expire.multiplier.value`) * TTL(n-1),
# where TTL(n-1) is the maximum TTL of rank (n-1)
# Example:
# number of popularity ranks = 8
# rank 0 = 1m (1 minute), rank 1 = 2m, rank 2 = 4m, rank 3 = 8m, rank 4 = 16m, rank 5 = 32m, rank 6 = 64m, rank 7 = 128m
# If object's TTL = 15 m it will assigned rank 4 (8 - 16 range)
# All objects with TTL <= 1m will be assigned rank 0
# All objects with TTL >= 128m will be assigned rank 7
#
L2.expire.multiplier.value=2

```

- **Java API**
```java
Builder b = new Builder("L2");
b.withAdmissionController(com.carrotdata.cache.controllers.ExpirationAwareAdmissionController.class.getName()).
.withExpireStartBinValue(120)
.withExpireBinMultiplier(1.5)
.withNumberOfPopularityRanks(10)
.withAdmissionQueueMinSizeRatio(0.1)
.withAdmissionQueueMaxSizeRatio(0.5)
.withAdmissionQueueStartSizeRatio(0.5)

// Set more configuration
...
Cache c = b.buildDiskCache();
``` 

## Promotion controller <a name="PromotionController"></a>

Interface: [`com.carrotdata.cache.controllers.PromotionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/PromotionController.java). 

The promotion controller determines whether an object that is accessed in a victim cache should be promoted to a parent cache. In a multi-level cache configuration, there is a parent-child (victim) relationship. When an object is accessed in the child (victim) cache and a promotion controller is present, it is up to the controller to decide whether the object should be promoted to the parent cache.

By default, there are no promotion controllers enabled. However, a basic logic is applied to make this decision: an object will be promoted to the parent cache only if its popularity in the victim cache exceeds a certain threshold (e.g., above the 90th percentile, or a 0.9 threshold). This popularity threshold is configurable.

**Configuration file:**

```bash
#
# Promote item from victim cache on hit. 
# This setting controls whether we allow objects to be inserted from a victim 
# back to a parent cache
#  
victim.promotion.on.hit=true

#
# Victim cache promotion popularity threshold. Only objects which popularity is above 90%
# will be promoted back to a parent cache
victim.promotion.threshold=0.9
```

**Java API:**

```java
Builder b = new Builder("L1");
b.withVictimCachePromoteOnHit(true).
.withVictimCachePromotionThreshold(0.95)

// Set more configuration
...
Cache c = b.buildMemoryCache();
```

Carrot Cache provides one implementation for `PromotionController` - [`AQBasedPromotionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AQBasedPromotionController.java), which is identical twin of a   [`AQBasedAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AQBasedAdmissionController.java) and has similar implementation and configuration options.

### Configuration <a name="PCConf"></a>

- **Config file**

```bash
#
# Class name for cache promotion controller implementation (no default)
#
promotion.controller.impl=com.carrotdata.cache.controllers.AQBasedPromotionController

#
# Promotion Queue start size in fraction of a full cache size
#
promotion.queue.size.ratio.start=0.5

# 
# Promotion Queue minimum size in fraction of a full cache size
#
promotion.queue.size.ratio.min=0.1

# 
# Promotion Queue maximum size in fraction of a full cache size
#
promotion.queue.size.ratio.max=0.5
```

- **Java API**
```java
Builder b = new Builder("L2");
b.withPromotionController(com.carrotdata.cache.controllers.AQBasedPromotionController.class.getName()).
.withPromotionQueueMinSizeRatio(0.1)
.withPromotionQueueMaxSizeRatio(0.5)
.withPromotionQueueStartSizeRatio(0.5)

// Set more configuration
...
Cache c = b.buildDiskCache();
```

## Throughput controller <a name="TputController"></a>

Interface: [`com.carrotdata.cache.controllers.ThroughputController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/ThroughputController.java)

The goal of this controller is to manage the write speed to an SSD-based cache. It achieves this by sending commands to the `AdmissionController` and `Scavenger`. When the current write throughput exceeds the maximum level set by the `write.avg.rate.limit` configuration, the throughput controller attempts to reduce it by requesting the other two controllers to adjust their parameters accordingly. A basic implementation is available: [`BaseThroughputController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/BaseThroughputController.java). 

> **Note:** This feature is EXPERIMENTAL and currently not recommended for use.

### Configuration <a name="TCConf"></a>

- **Config file**

```bash
#
# Class name for cache throughput controller implementation (no default)
#
throughput.controller.impl=com.carrotdata.cache.controllers.BaseThroughputController
```

- **Java API**
```java
Builder b = new Builder("L2");
b.withThroughputController(com.carrotdata.cache.controllers.BaseThroughputController.class.getName())
// Set more configuration
...
Cache c = b.buildDiskCache();
```

## Scavenger - garbage collector  <a name="Scavenger"></a>
Class: [`com.carrotdata.cache.Scavenger`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/Scavenger.java)

The `Scavenger` acts as the Garbage Collector of the system, responsible for disposing of deleted, expired, obsolete, and unpopular objects from the cache. By default, `Scavenger` is activated when the overall memory usage of the cache exceeds a predefined threshold. However, if the so-called `vacuum mode` is activated, `Scavenger` will run periodically, attempting to clean the cache even if its size has not yet reached the threshold. This proactive approach helps maintain optimal cache performance by preventing the accumulation of unnecessary data. The periodic clean-up can be particularly beneficial in scenarios where cache turnover is high, ensuring that only relevant data occupies memory. `Scavenger` employs a component called the [`RecyclingSelector`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/RecyclingSelector.java) to identify the best data segment candidates for garbage collection. `Carrot Cache` provides two implementations of these selectors: the [`MinAliveRecyclingSelector`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/MinAliveRecyclingSelector.java) (default) and the [`LRC - Least Recently Created RecyclingSelector`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/LRCRecyclingSelector.java). The `MinAliveRecyclingSelector` selects data segments based on the count of active objects within them, giving priority to segments with the fewest active objects, making them more likely to be processed for garbage collection. On the other hand, the `LRC` selector simply chooses the oldest data segment for garbage collection, regardless of the number of active objects. When object expiration is enabled through the corresponding `IndexFormat` implementation, the `MinAliveRecyclingSelector` is generally the preferable choice, as it more effectively targets segments with the least valuable data, optimizing cache performance. This approach helps ensure that the cache remains efficient and responsive, particularly in environments where data turnover is high.

### Configuration <a name="ConfScavenger"></a>

- **Config file**

```bash
#
# Class name for cache recycling controller implementation (used by Scavenger). Default implementation
# chooses data segments based on its proportion of an active objects - 
# those with the smallest ones come first. Another good option - 
# com.carrotdata.cache.controllers.LRCRecyclingSelector - Least Recently Created
#
recycling.selector.impl=com.carrotdata.cache.controllers.MinAliveRecyclingSelector

# 
# When to start GC (garbage collection) - size of the cache as a fraction of the maximum cache size 
#
scavenger.ratio.start=0.99

#
# When to stop GC (garbage collection) - size of the cache as a fraction of the maximum cache size
#
scavenger.ratio.stop=0.9

# 
# Discard cached entry if its popularity is in this lower percentile  - start value (minimum)
#
scavenger.dump.entry.below.min=0.1

#
# Discard cached entry if its popularity is in this lower percentile - stop value (maximum) 
#
scavenger.dump.entry.below.max=0.5

#
# Scavenger number of threads, increase this number if you have heavy writes
#
scavenger.number.threads=1

#
# Hint to a Scavenger on how to adjust current threshold of minimum popularity to keep object
# in the cache. This is used in coordination with Throughput controller
#
scavenger.dump.entry.below.step=0.05

#
# Vacuum cleaner interval in seconds
# Default: -1 - disabled
vacuum.cleaner.interval=60

#
# Minimum active data set ratio
# When vacuum mode is on, this parameter controls the goal for 
# a periodic vacuum process - minimum ratio of active to a total objects to keep
#
active.dataset.ratio.min=0.9

```

- **Java API**
```java
Builder b = new Builder("L2");

b.withRecyclingSelector(com.carrotdata.cache.controllers.MinAliveRecyclingSelector.class.getName()).
b.withScavengerStartMemoryRatio(0.99).
b.withScavengerStopMemoryRatio(0.9).
b.withScavengerNumberOfThreads(2).
b.withMinimumActiveDatasetRatio(0.9).
b.withScavengerDumpEntryBelowMin(0.1).
b.withScavengerDumpEntryBelowMax(0.5).
b.withScavengerDumpEntryBelowAdjStep(0.05).
b.withVacuumCleanerInterval(60)
// Set more configuration
...
Cache c = b.buildDiskCache();
```

## Expiration support <a name="Expiration"></a>

By default, `Carrot Cache` does not support object expiration. To enable this feature, you need to set an `IndexFormat` that includes expiration support (tip: all such classes have `WithExpire` in their names). Additionally, you can (optionally) configure an expiration-aware admission controller to further optimize the cache’s behavior regarding expired objects. We will discuss both options in more details to help you configure the cache according to your specific needs.

### Option 1 (without admission controller)

- **Config file**

```bash

# Set index format which supports object expiration
index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat

# We recommend using this selector
recycling.selector.impl=com.carrotdata.cache.controllers.LRCRecyclingSelector
``` 

- **JavaAPI** 

```java
Builder b = new Builder("L2");

b.withMainQueueIndexFormat(com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat.class.getName()).
b.withRecyclingSelector(com.carrotdata.cache.controllers.LRCRecyclingSelector.class.getName())
// Set more configuration
...
Cache c = b.buildDiskCache();
``` 

### Option 2 (with admission controller)

- **Config file**

```bash

# Set index format which supports object expiration
index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat

# We recommend using this selector (its default one, so you do not have to set explicitly)
recycling.selector.impl=com.carrotdata.cache.controllers.MinAliveRecyclingSelector
admission.controller.impl=com.carrotdata.cache.controllers.ExpirationAwareAdmissionController
``` 

- **JavaAPI** 

```java
Builder b = new Builder("L1");

b.withMainQueueIndexFormat(com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat.class.getName()).
.withRecyclingSelector(com.carrotdata.cache.controllers.MinAliveRecyclingSelector.class.getName()).
.withAdmissionController(com.carrotdata.cache.controllers.ExpirationAwareAdmissionController.class.getName());
// Set more configuration
...
Cache c = b.buildMemoryCache();
``` 

You can use the [`AQBasedExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/AQBasedExpirationAwareAdmissionController.java) for disk-based caches to reduce the overall write load on the disk. `Option 2` generally performs better in most scenarios, as it reduces load on the CPU and decreases the number of data segments that the `Scavenger` needs to process on average. However, as with any configuration, your mileage may vary (YMMV), so it’s recommended to test both options to determine which works best for your specific use case.

The default implementation of expiration support, [`com.carrotdata.cache.expire.ExpireSupportSecondsMinutes`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/expire/ExpireSupportSecondsMinutes.java), tracks expiration times in the range of [1 second to 16,384 minutes], which is sufficient for the majority of use cases. Any expiration value greater than this maximum will be adjusted to the maximum allowed value. The accuracy of the internal expiration time representation exceeds 99.7%, and the system guarantees that no item in the cache will survive beyond its expiration time limit.

If you require a larger expiration time range than 16,384 minutes (approximately 11 days), you can use the alternative implementation: [`com.carrotdata.cache.expire.ExpireSupportSecondsMinutesHours`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/expire/ExpireSupportSecondsMinutesHours.java), which supports a maximum expiration time of 8,192 hours (more than 341 days). This extended range can be particularly useful in applications where long-term caching is necessary.

> `Carrot Cache` uses only 2 bytes per object to store its expiration time. 

- **Config file**

```bash
# Expire support implementation
expire.support.impl=com.carrotdata.cache.expire.ExpireSupportSecondsMinutesHours

```

- **Java API**

```java

Builder b = new Builder("L1");
b.withExpireSupport(com.carrotdata.cache.expire.ExpireSupportSecondsMinutesHours.class.getName());

Cache c = b.buildMemoryCache();

```

## Persistence

Cache content can be saved to disk during shutdown and restored when the cache starts up. This feature ensures that cached data is preserved across restarts, reducing the need to repopulate the cache from scratch. By default, cache persistence is disabled, but it can be enabled through configuration settings to meet specific use cases where data retention is important. Enabling persistence can be particularly useful in scenarios where cache warm-up times need to be minimized, ensuring faster access to frequently used data right from the start. Data saving and loading are very fast, dependent only on available disk I/O throughput (GBs per second).

### Configuration <a name="ConfPersistence"></a>

- **Config file**

```bash
#
# Save cache content on process's shutdown
#
save.on.shutdown=false

#
# Save only cache 'L1'
#
L1.save.on.shutdown=true
```

- **Java API**

```java
Builder b = new Builder("L1");
b.withCacheSaveOnShutdown(true)

// Set more configuration
...
Cache c = b.buildMemoryCache();
```
## Compression

`Carrot Cache` supports server-side data compression, which is disabled by default. The compression algorithm used is `Zstandard`, with dictionary mode enabled. This approach is particularly efficient at compressing small to medium-sized objects, ranging from tens to hundreds of bytes, and offers significant advantages over client-side compression. In multiple benchmarks, we found that `Carrot Cache` compression is, on average, between **2 and 5.4 times** more efficient than client-side compression. This efficiency not only reduces storage requirements but also improves cache performance by minimizing the amount of data that needs to be read from or written to the disk. For detailed benchmark results, you can refer to our findings [here](https://github.com/carrotdata/membench#memcarrot-011-vs-memcached-1629). By default, `Carrot Cache` uses keys to train its internal dictionary, but this feature can be disabled through the cache configuration. Disabling this can be beneficial when keys are randomized and not easily compressible. By default, the cache creates a single compression dictionary by analyzing incoming data when cache operations begin. This approach works well if the cache workload pattern remains consistent, but it can lead to subpar performance when the workload changes frequently. `Carrot Cache` supports an **experimental** `continuously adaptive` mode, but this mode is disabled by default. When enabled, `Carrot Cache` monitors compression efficiency and, if it falls below a predefined threshold, initiates a new cycle of dictionary training. This process generates a new compression dictionary, which then replaces the existing one. Several configuration parameters control this process. Please refer to the next section for instructions on how to enable this mode and configure the related parameters.

### Configuration <a name="CompressionConf"></a>

- **Config file**

```bash
############################
# Compression configuration
############################

#
# Cache compression enabled
#
compression.enabled=true

#
# Compression block size
#
compression.block.size=4096

#
# Compression dictionary size. 
#
compression.dictionary.size=65536

#
# Compression level (0-22 for ZSTD), default is 3.
# You can try negative levels as well, such as -1
#
compression.level=-1

#
# Compression dictionary enabled
#
compression.dictionary.enabled=true

#
# Train dictionary on keys as well?
#
compression.keys.enabled=false

#
# Enable continously adaptive mode (dictionary re-training)
#
compression.retrain.enabled=false

#
# Re-training interval (seconds) - the minimum time interval 
# between re-training attempts
#
compression.retrain.interval=3600

#
# Re-training threshold - current average compression ratio 
# relative to a maximum registered during current session
#
compression.retrain.trigger.value=0.85

#
# Maximum number of compression dictionaries to keep
#
compression.max.dictionaries=50

```

- **Java API**

```java
Builder b = new Builder("L1");
b.withCacheCompressionEnabled(true).
withCacheCompressionBlockSize(4096).
withCacheCompressionDictionarySize(1_000_000).
withCacheCompressionLevel(-1).
withCacheCompressionDictionaryEnabled(true).
withCacheCompressionKeysEnabled(false).
withAdaptiveCompressionEnabled(true).
withCompressionRetrainInterval(3600).
withCompressionRetrainTriggerValue(0.85).
withCompressionMaxDictionaries(50);

// Set more configuration
...
Cache c = b.buildMemoryCache();
```

## True Data Tiering <a name="TrueDataTiering"></a>

`Carrot Cache` supports `True Data Tiering`, which distinguishes it from the simpler `Data Tiering` found in some other cache implementations, such as `Redis Enterprise` or `Memcached extstore`. `Data Tiering` refers to the ability to support multi-level cache configurations, with RAM serving as L1 and SSD as L2. The key difference between `True Data Tiering` and standard `Data Tiering` lies in how `Carrot Cache` handles disk-based caches: it stores both keys and values on disk, without keeping keys in memory. This approach results in an exceptionally low RAM overhead— as little as 10 bytes per cached object on SSD.

This efficiency allows `Carrot Cache` to store virtually any object on disk, regardless of its size, making it an ideal solution for applications with large datasets. In contrast, competitors often require significantly more RAM, with overheads of 100+ bytes per cached object, which can limit their ability to handle large-scale, disk-based caching efficiently.

## Object Cache <a name="ObjectCache"></a>

Class: [`com.carrotdata.cache.ObjectCache`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/ObjectCache.java)

The `Cache` class provides a low-level API and supports only byte arrays and direct memory pointers as keys and values. To work with Java objects, you need to use the `ObjectCache` class. The `ObjectCache` class internally handles the serialization and deserialization of Java objects into byte arrays using the **Kryo** serialization library. 

The `Builder` class provides an API to create both memory-based and disk-based object caches.  

### Usage example

```java
Builder b = new Builder("L1");
b.withCacheCompressionEnabled(true);

// Set more configuration
...
// Create in-memory object cache
ObjectCache c = b.buildObjectMemoryCache();

// Put key value pair with expiration time 120 sec
// Expiration time is the absolute time in ms
c.put("key", "value", System.currentTimeMillis() + 120 * 1000);

// Read value
String value = (String) c.get("key")
``` 

The `ObjectCache` class provides generic methods such as `get(Object key)`, `put(Object key, Object value, long expire)`, `delete(Object key)`, and `exists(Object key)`. Its API is more limited compared to the `Cache` API. Before using `ObjectCache` you may need (optionally) to customize `Kryo` serializers. You can do this by adding custom class serializers to `Kryo` using the `addSerdeInitializationListener(SerdeInitializationListener listener)` method in the `ObjectCache` API.

```java
public static interface SerdeInitializationListener {
    void initSerde(Kryo kryo);
}
```

Use `SerdeInitializationListener` if you have classes that `Kryo` cannot serialize or deserialize by default. For more details, please refer to the [Kryo documentation](https://github.com/EsotericSoftware/kryo).

### On heap cache

To improve object cache performance, you can enable a fast on-heap cache using Caffeine. To do this, set the maximum on-heap cache size to any positive value — by default, it’s 0, which means the on-heap cache is disabled. The on-heap cache can significantly boost read performance, as it stores hot data directly in the Java heap. However, it will increase memory usage within the JVM. If persistence is enabled for the object cache, the on-heap cache is also persistent — it will save data to disk during cache or application shutdown. The on-heap cache acts as an L1 cache, holding the most frequently accessed entries. When entries are evicted from the L1 (on-heap) cache, they are promoted to the L2 cache, which is the object cache backed by either off-heap memory or disk.

```java
Builder b = new Builder("L1");
b.withCacheCompressionEnabled(true);
// Sets maximum on heap cache size to 100000 entries
b.withOnHeapMaxCacheSize(100_000);
// Set more configuration
...
// Create in-memory object cache
ObjectCache c = b.buildObjectMemoryCache();

// Put key value pair with expiration time 120 sec
// Expiration time is the absolute time in ms
c.put("key", "value", System.currentTimeMillis() + 120 * 1000);

// Read value
String value = (String) c.get("key")
``` 
