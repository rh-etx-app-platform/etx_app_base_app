# Parasol Application

Demo application for Red Hat Application Platform workshops.

## Configuration

This application connects to external PostgreSQL and Kafka services deployed in the OpenShift cluster.

**Development mode** (DevSpaces):
- PostgreSQL: `parasol-db.etx-app-dev.svc.cluster.local:5432`
- Kafka: `parasol-kafka-kafka-bootstrap.etx-app-dev.svc.cluster.local:9092`
- Environment variables injected by DevSpaces devfile

**Production mode** (OpenShift deployment):
- Uses Kubernetes secrets and ConfigMaps
- Deployed via Argo CD GitOps workflow

Dev Services (Testcontainers) are disabled - see `src/main/resources/application.properties` for details.

## Application Platform Alignment

This repository is currently the temporary implementation reference for the standalone Application Platform MVP.

It is not the long-term owner of:

- platform strategy
- bootstrap repository contracts
- grouped shared services ownership
- the canonical application repository model

Those responsibilities now belong to:

- `etx_app_platform_index`
- `etx_app_platform_bootstrap`
- `etx_app_platform_services`
- `etx_app_base_app`

In the current phase, this repository remains the execution and validation bridge while the target repository structure is implemented progressively.

Language policy: all committed repository content must be written in English. See [CONTRIBUTING.md](./CONTRIBUTING.md).

!By default the app will assume there is a chat model on https://localhost:8000/v1 that exposes an OpenAI endpoint!

# Using Ollama

If you would like to use [Ollama](https://ollama.com/) instead, first install/run Ollama on your machine. Then do one of the following:

## Building the app
When building the app, run `./mvnw clean package -DskipTests -Pollama` (or `quarkus build --clean --no-tests -Dollama`)

## Running dev mode
When running dev mode, run `./mvnw quarkus:dev -Pollama` (or `quarkus dev -Dollama`).

## Running tests
When running tests, run `./mvnw verify -Pollama` (or `quarkus build --tests -Dollama`)

## Running the app outside dev mode
If you want to run the app outside dev mode, first build the app as described above, then run `java -Dquarkus.profile=ollama,prod -jar target/quarkus-app/quarkus-run.jar`

# Using Jlama

[Jlama](https://github.com/tjake/Jlama) is a pure Java inference engine. Using it the LLM inference will be executed directly embedded in the same JVM running the Quarkus application.

## Building the app
When building the app, run `./mvnw clean package -DskipTests -Pjlama` (or `quarkus build --clean --no-tests -Djlama`)

## Running dev mode
When running dev mode, run `./mvnw quarkus:dev -Pjlama` (or `quarkus dev -Djlama`).

## Running tests
When running tests, run `./mvnw verify -Pjlama` (or `quarkus build --tests -Djlama`)

## Running the app
To run the app outside dev mode first run the app as described above, then run `java --enable-preview --enable-native-access=ALL-UNNAMED --add-modules jdk.incubator.vector -Dquarkus.profile=jlama,prod -jar target/quarkus-app/quarkus-run.jar`. This command launching the JVM enabling the Vector API that are required by Jlama, but still only a preview feature.
