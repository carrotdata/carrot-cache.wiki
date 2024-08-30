# Table of contents

1. [Introduction](#Introduction)
2. [High Level Architecture](#Architecture)
3. [Cache](#Cache)
4. [IOEngine](#IOEngine)
5. [Memory Index](#MemoryIndex)
6. [Eviction Policy](#Eviction)
7. [Index Format](#IndexFormat)
8. [Promotion controller](#PromotionController)
9. [Throughput controller](#TputController)
10. [Data readers and writers](#DataReaderWriters)
11. [Scavenger - garbage collector](#Scavenger)
12. [Persistence](#Persistence)
13. [Compression](#Compression)
14. [True Data Tiering](#TrueDataTiering)

## Introduction
The Carrot Cache (CC) project is dedicated to revolutionizing data caching by offering a flexible framework that allows users to build custom caching solutions with ease. At its core, CC is a 100% Java-based solution that leverages off-heap memory to significantly reduce the impact on Java garbage collection (GC), ensuring optimal performance even under heavy loads. 

Designed as a powerful Java library, Carrot Cache provides developers with advanced caching capabilities right out of the box. Unlike other widely-used Java caches like Caffeine or Guava Cache, CC stands out for its exceptional scalability—capable of handling billions of objects—along with innovative features such as real-time data compression and multi-level caching configurations. These configurations include hybrid caching, which spans from RAM to SSD, and tandem caching that combines RAM with compressed RAM for enhanced efficiency.

Moreover, Carrot Cache is not just a standalone library; it serves as the backbone of our Memcached-compatible caching server, [Memcarrot](https://github.com/carrotdata/memcarrot). By integrating CC, Memcarrot offers a cutting-edge solution for developers looking to implement scalable, efficient, and highly customizable caching strategies in their applications.

With its robust architecture and innovative features, Carrot Cache is poised to set new standards in the world of data caching, making it an indispensable tool for developers focused on performance and scalability.

---
## High Level Architecture <a name="Architecture"></a>

![Carrot Cache High Level Architecture](https://github.com/carrotdata/carrot-cache/blob/main/assets/CarrotCache.png)

Picture 1. High level architecture (Hybrid, L1 -> L2, L2 level is shown)

## Cache

Class: [`com.carrotdata.cache.Cache`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/Cache.java)

The top-level entry point for `Carrot Cache` provides API access to the cache with methods such as `get(key)`, `put(key, value)`, and many others. Instances of this class are typically created using the [`Builder`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/Builder.java) helper. For usage examples, refer to the [Quick Start](https://github.com/carrotdata/carrot-cache/wiki/Quick-start) section.

The cache delegates all actual data operations to an instance of [`IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/io/IOEngine.java), manages garbage collection via the [`Scavenger`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/Scavenger.java), and controls optional controllers such as [`Throughput`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/ThroughputController.java), [`Admission`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/AdmissionController.java), and [`Promotion`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/carrot-cache/controllers/PromotionController.java). These controllers are optional and disabled by default.

## IOEngine
Class: [`com.carrotdata.cache.io.IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/IOEngine.java)

[`IOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/IOEngine.java) manages data access operations such as reading and writing. The actual read and write processes are handled by [`DataReader`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataReader.java) and [`DataWriter`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/DataWriter.java), respectively. These components are pluggable, allowing for custom implementations to support functionalities like data compression/decompression and encryption.

`Carrot Cache` offers two `IOEngine` implementations: [`OffheapIOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/OffheapIOEngine.java) for memory-based caches and [`FileIOEngine`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/io/FileIOEngine.java) for disk-based caches.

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
```

- **Java API**
```java
Builder b = new Builder("L2");
b.withCacheEvictionPolicy(com.carrotdata.cache.eviction.FIFOEvictionPolicy.class.getName())
// Set more configuration
...
Cache c = b.buildDiskCache();
```
## Index Format <a name="IndexFormat"></a>

Interface: [`com.carrotdata.cache.index.IndexFormat`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/index/IndexFormat.java).

## Data segments <a name="DataSegments"></a>

Data segments are the storage locations for cached objects, and they can be located either in memory or on disk. The size of a data segment is configurable, making it one of the few parameters you may need to adjust based on your caching needs. The maximum size for a data segment is 2GB, with the default size set at 4MB. The size of a data segment essentially determines the maximum object size that the cache can store. For more detailed information, please refer to the [Configuration Guide](https://github.com/carrotdata/carrot-cache/wiki/Configuration-guide).

### Configuration <a name="DataSegmentsConf"></a>

- **Config file**
```bash
# 
# Default for all caches  
# Data segment size 
data.segment.size=4194304
# For cache 'L2'
L2.data.segment.size=10000000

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

### Configuration <a name="ACConf"></a>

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
 
[`ExpirationAwareAdmissionController`](https://github.com/carrotdata/carrot-cache/blob/main/src/main/java/com/carrotdata/cache/controllers/ExpirationAwareAdmissionController.java) - provides waiting queue, where incoming object's fingerprints (8 bytes) are stored. If new object fingerprint is already in this queue its fingerprint is deleted from a queue and object is admitted to a cache, otherwise controller calculate its fingerprint (key's 8 - bytes hash) and puts it into a waiting queue. Queue is FIFO.

## Promotion controller <a name="PromotionController"></a>

## Throughput controller <a name="TputController"></a>

## Data readers and writers <a name="DataReaderWriters"></a>

## Scavenger - garbage collector  <a name="Scavenger"></a>

## Persistence

## Compression

## True Data Tiering <a name="TrueDataTiering"></a>





