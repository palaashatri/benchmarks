# OpenJDK Production Workload Benchmarks

## Build / Run / Install

Requirements: JDK 17 or newer and git. The controller builds itself with the Maven wrapper on first use.

```bash
./benchctl doctor
./benchctl discover-runtimes
./benchctl plan experiments/quick.yaml
./benchctl run experiments/quick.yaml
```

On Windows use `benchctl.cmd` in place of `./benchctl`.

Controller tests and repository checks:

```bash
./mvnw -B -f tools/benchctl/pom.xml test
./benchctl hygiene
```
