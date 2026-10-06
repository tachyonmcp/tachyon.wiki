# Tachyon versus Java frameworks

Naive Tachyon implementation compared with other java frameworks.

See: https://github.com/tachyonmcp/benchmark-mcp-servers-v2/tree/tachyon-server

One local ARM64 run on 2026-10-06. Each server ran separately with 50 virtual users, 15 seconds of ramp-up, five minutes at full load, and 10 seconds of ramp-down. Each iteration includes 50 ms of think time. The first 60 seconds are excluded from tool latency metrics. All server containers had verified limits of 2 CPUs and 2 GiB; Redis was flushed and seeded before each run.

| Implementation | MCP RPS | Avg tool latency (ms) | Avg RAM (MiB) | HTTP / MCP failures |
|---|---:|---:|---:|---:|
| Quarkus | 6,717 | 1.06 | 176.8 | 0 / 0 |
| Micronaut | 6,609 | 1.43 | 203.0 | 0 / 0 |
| **Tachyon 1.0.0** | **6,508** | **1.47** | **188.4** | **0 / 0** |
| Spring MVC | 6,305 | 1.40 | 325.4 | 0 / 0 |
| Spring virtual threads | 6,146 | 1.46 | 305.2 | 0 / 0 |
| Spring WebFlux | 6,023 | 1.71 | 619.6 | 0 / 0 |

All workload checks passed for all six implementations. The run completed 12,451,216 counted MCP requests.

| Implementation | Search avg (ms) | Cart avg (ms) | Checkout avg (ms) |
|---|---:|---:|---:|
| Quarkus | 1.23 | 1.10 | 0.86 |
| Micronaut | 1.54 | 1.52 | 1.23 |
| Tachyon 1.0.0 | 1.99 | 1.37 | 1.06 |
| Spring MVC | 1.66 | 1.22 | 1.31 |
| Spring virtual threads | 1.67 | 1.29 | 1.42 |
| Spring WebFlux | 2.02 | 1.65 | 1.48 |

MCP RPS counts initialize, tools/call, and tools/list requests across the whole run, including warmup and ramps. It excludes notifications/initialized and session DELETE. Each workload iteration has eight counted MCP requests; actual HTTP request counts differ with session behavior.

| Implementation | Actual HTTP requests per workload iteration |
|---|---:|
| Quarkus | 16 |
| Micronaut | 12 |
| Tachyon 1.0.0 | 12 |
| Spring MVC | 16 |
| Spring virtual threads | 16 |
| Spring WebFlux | 16 |

These are measurements of the existing implementations, including their session modes and I/O concurrency. They do not isolate SDK overhead or establish a general framework ranking. Tachyon overlaps async Redis commands with HTTP, while the existing synchronous Spring implementations perform several operations sequentially.

All tested runtimes were Temurin Java 21.0.12.1 except java-vt, which used Java 25.0.4.1. For java-vt, the same application source was built on the Java 25 Alpine runtime because Podman could not inspect or run the downloaded default Java 25 Ubuntu base image. The repository Dockerfile was left unchanged; the exact local Dockerfile is archived under reproduction/.

Resource sampling used Podman 5.6.0 in an 8-vCPU, 8-GiB VM. The collector supports Podman's reported CPU percentage when the previous system CPU counter is absent. RAM values are MiB and cover the entire run, including warmup. k6 was version 2.3.0.

Raw k6 and resource data are in each server directory. summary.json contains the suite consolidation; environment.json and reproduction/ contain the runtime details and local runner configuration. execution.log contains the complete validation and benchmark run log.
