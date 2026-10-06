# Tachyon versus Java frameworks

This table combines the Tachyon rerun (20261006_200227) with the five Java framework measurements from the original suite (20261006_171349). All measurements were made on 2026-10-06. The original raw results and reports are preserved.

The benchmark configuration, Redis and catalog API configuration, host metadata, k6 version, workload and container limits match between the runs. Each implementation was measured once, sequentially: 50 VUs, 15-second ramp-up, five minutes at full load, 10-second ramp-down, 50 ms think time, and 60 seconds excluded from tool latency. Server limits were 2 CPUs / 2 GiB on an ARM64 VM with 8 vCPUs / 8 GiB.

| Implementation | MCP req/s | Avg tool ms | P95 tool ms* | Avg RAM MiB | Measurement |
|---|---:|---:|---:|---:|---|
| Tachyon 1.0.0 | 6,783 | 1.062 | 2.74 | 172.2 | Tachyon rerun |
| Quarkus | 6,717 | 1.063 | 2.86 | 176.8 | Original suite |
| Micronaut | 6,609 | 1.431 | 3.48 | 203.0 | Original suite |
| Spring MVC | 6,305 | 1.397 | 3.65 | 325.4 | Original suite |
| Spring virtual threads | 6,146 | 1.461 | 3.61 | 305.2 | Original suite |
| Spring WebFlux | 6,023 | 1.715 | 3.79 | 619.6 | Original suite |

All workload checks passed for every measurement; HTTP and MCP errors were zero.

Tachyon uses EPOLL with JsonSchemaValidator.noop() for input and output. Quarkus MCP 1.10.1 generates schemas and checks required arguments and expected JSON types, but its benchmark does not perform full tool JSON Schema validation. Thus disabling full schema validation in Tachyon removes that additional workload relative to Quarkus; it does not make every implementation detail identical. [Quarkus 1.10.1 argument handling](https://github.com/quarkiverse/quarkus-mcp-server/blob/1.10.1/core/runtime/src/main/java/io/quarkiverse/mcp/server/runtime/FeatureManagerBase.java#L250).

This is a valid descriptive comparison of these local measurements, rather than evidence of a statistically established framework ranking. Tachyon's observed throughput is about 1% above Quarkus, and their average tool latencies are effectively tied; one sample per implementation cannot establish that this small difference is repeatable.

The implementations retain different session behavior and I/O concurrency. Each iteration has eight counted MCP requests; Tachyon and Micronaut send 12 actual HTTP requests per iteration, while the other implementations send 16. Java-vt uses Temurin Java 25.0.4.1 on Alpine; the others use Java 21.0.12.1. See the [original comparison](../20261006_171349/comparison.md) for runtime details.

MCP req/s includes initialize, tools/call and tools/list across the complete run, including warmup and ramps; notifications and session DELETE are excluded. RAM covers the whole sampled run. *P95 tool ms is the suite's count-weighted mean of the three individual tool P95s, not the percentile of a pooled latency distribution.

| Implementation | Search avg ms | Cart avg ms | Checkout avg ms |
|---|---:|---:|---:|
| Tachyon 1.0.0 | 1.460 | 0.985 | 0.741 |
| Quarkus | 1.234 | 1.099 | 0.857 |
| Micronaut | 1.537 | 1.523 | 1.233 |
| Spring MVC | 1.659 | 1.217 | 1.314 |
| Spring virtual threads | 1.671 | 1.290 | 1.420 |
| Spring WebFlux | 2.020 | 1.648 | 1.477 |


---
See: https://github.com/tachyonmcp/benchmark-mcp-servers-v2/tree/tachyon-server


