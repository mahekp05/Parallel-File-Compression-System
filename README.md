# Parallel File Compression System

## Overview

A multithreaded file compression system built in C/C++ using POSIX threads. The system parallelizes compression workloads across multiple worker threads, achieving a **5.6× throughput improvement** compared to sequential execution.

## Tech Stack

* C/C++
* POSIX Threads (pthreads)
* Mutexes
* Concurrent File I/O

## Architecture

```text
Input File
    ↓
Task Queue
    ↓
Worker Threads
    ↓
Compression
    ↓
Output File
```

## Key Features

* Parallel file compression using worker threads
* Thread-safe task queue protected by mutexes
* Dynamic workload partitioning across threads
* Concurrent file processing and buffering
* Producer-consumer architecture for task distribution

## Performance

* Achieved **5.6× higher throughput** than a sequential implementation
* Reduced processing bottlenecks through parallel task execution
* Improved CPU utilization on multi-core systems
* Minimized synchronization overhead through efficient thread coordination

## Key Learnings

* Multithreaded systems design
* POSIX thread management
* Mutex synchronization
* Producer-consumer architectures
* Concurrent file processing
* Performance optimization and scalability
