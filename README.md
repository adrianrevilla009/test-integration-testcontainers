# test-integration-testcontainers

Integration tests for an Orders service that run against real Postgres, Kafka, Redis and emulated AWS in throwaway Docker containers, plus HTTP stubs and async assertions. It is useful as a set of small, working patterns you can copy into a Java project.

## Goal

Show, with the smallest code that still works, how to replace in-memory fakes and mocks with real dependencies in tests. Each folder isolates one technique so you can read it in a few minutes and lift it into your own project. Nothing here is a framework or a library; it is a reference.

## What is inside

| Folder | What it shows | Docker | Run |
| --- | --- | --- | --- |
| [`postgres`](./postgres) | JDBC tests against a PostgreSQL container, shared per class | yes | `cd postgres && mvn -q test` |
| [`kafka`](./kafka) | Produce and consume order events on a Kafka container, per-key ordering | yes | `cd kafka && mvn -q test` |
| [`redis`](./redis) | Cache hit, miss, expiry and counter tests on a generic Redis container | yes | `cd redis && mvn -q test` |
| [`service-connection`](./service-connection) | Spring Boot datasource wired to a container with `@ServiceConnection` | yes | `cd service-connection && mvn -q test` |
| [`wiremock-mockserver-stubs`](./wiremock-mockserver-stubs) | WireMock and MockServer stubs with delay and connection faults | MockServer half only | `cd wiremock-mockserver-stubs && mvn -q test` |
| [`awaitility-async`](./awaitility-async) | Awaitility polling and timeout messages for async code | no | `cd awaitility-async && mvn -q test` |
| [`localstack`](./localstack) | S3 and SQS tests against LocalStack | yes | `cd localstack && mvn -q test` |

## Repository layout

```
.
├── awaitility-async/            # Awaitility tests, no container
├── kafka/                       # KafkaContainer (confluentinc/cp-kafka:7.6.1)
├── localstack/                  # LocalStack 3.8.1 with S3 and SQS
├── postgres/                    # PostgreSQL 16.4 container, plain JDBC
├── redis/                       # GenericContainer (redis:7.4.1-alpine) + Jedis
├── service-connection/          # Spring Boot 3.3.5 app + @ServiceConnection
├── wiremock-mockserver-stubs/   # WireMock (in-process) and MockServer (container)
├── LICENSE                      # MIT
└── README.md
```

Every folder is a standalone Maven project with its own `pom.xml` and a single test class (two in `wiremock-mockserver-stubs`) under `src/test/java/lab/`. `service-connection` also has a small app class in `src/main/java/lab/`. There is no parent POM and no wrapper script, so each project is built on its own.

## Versions used

| Item | Version |
| --- | --- |
| Java (`maven.compiler.release` / `java.version`) | 21 |
| Testcontainers (BOM, all folders except `service-connection`) | 1.20.4 |
| Spring Boot (`service-connection`, manages its own Testcontainers version) | 3.3.5 |
| JUnit Jupiter (plain Maven folders) | 5.11.3 |
| Maven Surefire plugin | 3.5.2 |

Container images are pinned in the test sources: `postgres:16.4-alpine`, `confluentinc/cp-kafka:7.6.1`, `redis:7.4.1-alpine`, `localstack/localstack:3.8.1` and `mockserver/mockserver:5.15.0`.

## Prerequisites

- Java 21 and Maven 3.8 or newer
- A running Docker daemon (every folder except `awaitility-async`, and the WireMock half of `wiremock-mockserver-stubs`)
- Network access to pull the images above the first time (afterwards they are cached locally)

## How to run

Run one folder at a time, as shown in the table. To run everything from the repository root:

```bash
for d in */; do (cd "$d" && mvn -q test) || break; done
```

To run a single test class or method inside a folder, use Surefire's `-Dtest` filter, for example `cd postgres && mvn -q test -Dtest=OrdersPostgresTest#insertAndQuery`.

## How to read it

Start with `postgres` for the basic container lifecycle, then `service-connection` for the Spring Boot version. Continue with `kafka`, `redis` and `localstack` to see containers for other systems, and finish with `wiremock-mockserver-stubs` and `awaitility-async` for faults and asynchronous assertions. Each folder README follows the same structure: goal, how to run, what the tests prove, trade-offs and when not to use it. All folders were run locally with their tests passing.

## Troubleshooting

- **`Could not find a valid Docker environment`**: the Docker daemon is not running or not reachable by your user. Start it and retry.
- **First run is slow**: Testcontainers is pulling images. The timings quoted in the folder READMEs include container startup on a warm image cache.
- **Port conflicts**: not an issue by design; the tests read the mapped host and port from the container and never use fixed ports.
- **Timing-based tests** (`redis` expiry, `wiremock-mockserver-stubs` timeouts) may need larger margins on a very slow CI machine.

## Useful links

- [Testcontainers for Java](https://java.testcontainers.org/)
- [Spring Boot: Testcontainers support and `@ServiceConnection`](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Awaitility](http://www.awaitility.org/)
- [WireMock](https://wiremock.org/docs/) and [MockServer](https://www.mock-server.com/)
- [LocalStack](https://docs.localstack.cloud/)

## License

MIT, see [`LICENSE`](./LICENSE).
