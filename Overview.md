## Introduction
The Carrot Cache (CC) project is dedicated to revolutionizing data caching by offering a flexible framework that allows users to build custom caching solutions with ease. At its core, CC is a 100% Java-based solution that leverages off-heap memory to significantly reduce the impact on Java garbage collection (GC), ensuring optimal performance even under heavy loads. 

Designed as a powerful Java library, Carrot Cache provides developers with advanced caching capabilities right out of the box. Unlike other widely-used Java caches like Caffeine or Guava Cache, CC stands out for its exceptional scalability—capable of handling billions of objects—along with innovative features such as real-time data compression and multi-level caching configurations. These configurations include hybrid caching, which spans from RAM to SSD, and tandem caching that combines RAM with compressed RAM for enhanced efficiency.

Moreover, Carrot Cache is not just a standalone library; it serves as the backbone of our Memcached-compatible caching server, [Memcarrot](https://github.com/carrotdata/memcarrot). By integrating CC, Memcarrot offers a cutting-edge solution for developers looking to implement scalable, efficient, and highly customizable caching strategies in their applications.

With its robust architecture and innovative features, Carrot Cache is poised to set new standards in the world of data caching, making it an indispensable tool for developers focused on performance and scalability.

---
## High Level Architecture

![Carrot Cache High Level Architecture](https://github.com/carrotdata/carrot-cache/blob/main/assets/CarrotCache.png)

Picture 1. High level architecture (Hybrid, L1 -> L2, L2 level is shown)
---
## Cache

## IOEngine

## MemoryIndex

## Data segments

## Eviction policies

## Admission controller

## Promotion controller

## Throughput controller

## Data readers and writers

## Scavenger - garbage collector  

## Persistence

## Compression

## True Data Tiering





