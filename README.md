# OpenJDK Production Workload Benchmarks

An OpenJDK HotSpot production-workload and regression suite: 13 production-shaped workloads plus a Java 8-bytecode compatibility workload, driven by a Java controller that discovers installed JDKs, probes supported collectors and runtime capabilities, plans valid experiment combinations, and keeps smoke output separate from measurement-valid benchmark output. It runs the same way on Linux, Windows and macOS.

## Features

- Fourteen workloads (`00`–`13`) covering startup, warm-up, JIT, code cache, GC, allocation, memory, concurrency, Vector API, FFM and container behaviour.
- Runtime discovery and experiment planning for JDK 8 through JDK 25, with only runtime-supported collectors (Serial, Parallel, CMS, G1, ZGC, Shenandoah and Epsilon).
- A Java 8-bytecode compatibility lane that builds one hashed JAR per experiment and reuses that exact artifact across JDK 8–25.
- Process-tree telemetry for workloads `02`, `10` and `11`: the gateway and every child JVM are sampled, logged and captured.
- Shared open-loop, coordinated-omission-safe HdrHistogram load generation, statistical and host-preflight validity gates, and readable HTML reports with charts.
- Explicit result safety: every result carries `run_kind`, `implementation_tier`, `measurement_valid`, `invalid_reasons` and `warnings`; unknown measurements are `null`, never fake zeroes, and comparison refuses invalid results.

## Requirements

- JDK 17 or newer
- git

The Maven wrapper is included; the controller builds itself on first use.

## Build

```bash
./mvnw -B -f tools/benchctl/pom.xml test     # controller unit tests
./benchctl hygiene                           # repository hygiene and scope gate
```

## Run

```bash
./benchctl doctor
./benchctl discover-runtimes
./benchctl list-runtimes
./benchctl list-workloads
./benchctl plan experiments/quick.yaml
./benchctl run experiments/quick.yaml
```

On Windows use `benchctl.cmd` and `mvnw.cmd` in place of `./benchctl` and `./mvnw`.

Measurement runs on a controlled host:

```bash
./benchctl preflight
./benchctl fetch-jdks --feature 17 --feature 21
./benchctl validate experiments/tier2-matrix.yaml
./benchctl plan experiments/tier2-matrix.yaml
./benchctl run experiments/tier2-matrix.yaml
./benchctl report results/<run-id>           # readable HTML report with charts
```

## Usage

Each workload is an independent Maven project with its own wrapper (`app` is the workload, `harness` drives it), for example:

```bash
(cd benchmarks/01-fintech-ledger/app && ./mvnw -B test)
(cd benchmarks/01-fintech-ledger/harness && ./mvnw -B test)
```

The experiment files use JSON syntax because JSON is valid YAML, so the controller needs no YAML library.
