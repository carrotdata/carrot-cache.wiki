## Scavenger (Garbage Collector) tuning <a name="Scavenger"></a>

By default, `Carrot Cache` runs the `Scavenger` in a single thread. If the `Scavenger` cannot keep up with the update rates, you can increase the number of threads to enhance its performance. Additionally, there are two other configuration options that significantly impact `Scavenger`'s efficiency: `scavenger.dump.entry.below.min` and `scavenger.dump.entry.below.max`. Increasing these values will boost `Scavenger`'s performance, but it’s important to note that this may also affect the overall cache hit rate.

To achieve optimal `Scavenger` performance across various workloads, carefully adjusting these configuration settings is crucial. Below are recommended configuration options: performance - oriented and efficiency-oriented (hit rate):

### Performance

```bash
# Define disk-based cache with a logical name `L2`
cache.names=L2
cache.types=file

# Run 4 threads
L2.scavenger.number.threads=4
# Dump all objects
L2.scavenger.dump.entry.below.min=1.0
L2.scavenger.dump.entry.below.max=1.0
# Use MinAliveRecyclingSelector - process data segments with minimal active objects ratio first
L2.recycling.selector.impl=com.carrotdata.cache.controllers.MinAliveRecyclingSelector
# Enable expiration support
L2.index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat
# Set expiration - aware AQ-based admission controller
L2.admission.controller.impl=com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionController
```   

```java

Builder b = new Builder("L2");

b.withScavengerNumberOfThreads(4).
  withScavengerDumpEntriesBelowMin(1.0).
  withScavengerDumpEntriesBelowMax(1.0).
 // Enable expiration support and set the best config
  withRecyclingSelector(com.carrotdata.cache.controllers.MinAliveRecyclingSelector.class.getName()).
  withAdmissionController(com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionController.class.getName()).
  withMainQueueIndexFormat(com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat.class.getName())
Cache c = b.buildDiskCache();
```

### Efficiency

```bash
# Define disk-based cache with a logical name `L2`
cache.names=L2
cache.types=file

# Run 4 threads
L2.scavenger.number.threads=2
# Dump all objects
L2.scavenger.dump.entry.below.min=0.1
L2.scavenger.dump.entry.below.max=0.2
# Use MinAliveRecyclingSelector - process data segments with minimal active objects ratio first
L2.recycling.selector.impl=com.carrotdata.cache.controllers.MinAliveRecyclingSelector
# Enable expiration support
L2.index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat
# Set expiration - aware AQ-based admission controller
L2.admission.controller.impl=com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionController
```   

```java

Builder b = new Builder("L2");

b.withScavengerNumberOfThreads(4).
  withScavengerDumpEntriesBelowMin(0.1).
  withScavengerDumpEntriesBelowMax(0.2).
  // Enable expiration support and set the best config
  withRecyclingSelector(com.carrotdata.cache.controllers.MinAliveRecyclingSelector.class.getName()).
  withAdmissionController(com.carrotdata.cache.controllers.AQBasedExpirationAwareAdmissionController.class.getName()).
  withMainQueueIndexFormat(com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat.class.getName())

Cache c = b.buildDiskCache();
```

## Thread Local Storage usage <a name="TLS"></a>

By default, `Carrot Cache` enables thread-local storage support, which helps improve overall performance by reducing contention and overhead. This optimization is particularly effective if your application uses fixed or limited thread pools. However, if your application does not utilize thread pooling and instead creates new threads on demand, you will need to disable this configuration option. Failing to do so could lead to inefficiencies, as the benefits of thread-local storage diminish when threads are frequently created and destroyed.

```bash
cache.names=L1
cache.types=memory
L1.tls.supported=false

```

```java

Builder b = new Builder("L1");
 b.withTLSSupported(false);

Cache c = b.buildMemoryCache();
```