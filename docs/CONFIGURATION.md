# Application Configuration Guide

This document explains the configuration in `src/main/resources/application.properties` for the Parasol application.

## Overview

The application uses **external cluster services** instead of Quarkus Dev Services (Testcontainers). This provides:

- ✅ Consistent environment across development and production
- ✅ Only Red Hat certified container images
- ✅ Shared services across team workspaces
- ✅ Easier debugging of integration issues

## Architecture

```
etx-app-dev namespace
├── parasol-db (PostgreSQL 17)
└── parasol-kafka (AMQ Streams 3.9.0)

DevSpaces Workspace
└── Quarkus app → connects via environment variables
```

## Configuration Profiles

### Development Profile (`%dev`)

Used when running: `./mvnw compile quarkus:dev`

**Environment Variables (injected by DevSpaces devfile):**
- `POSTGRESQL_HOST=parasol-db.etx-app-dev.svc.cluster.local`
- `POSTGRESQL_DATABASE=parasol`
- `POSTGRESQL_USER=parasol`
- `POSTGRESQL_PASSWORD=parasol`
- `KAFKA_BOOTSTRAP_SERVERS=parasol-kafka-kafka-bootstrap.etx-app-dev.svc.cluster.local:9092`

**Key Settings:**
```properties
# Disable Dev Services
%dev.quarkus.datasource.devservices.enabled=false
%dev.quarkus.kafka.devservices.enabled=false

# Connect to external PostgreSQL
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST}:5432/${POSTGRESQL_DATABASE}

# Connect to external Kafka
%dev.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS}
```

### Production Profile (`%prod`)

Used when running as a container in OpenShift.

**Environment Variables (injected by Kubernetes deployment):**
- From `parasol-db-secret` Secret
- From `parasol-kafka-config` ConfigMap

**Key Settings:**
```properties
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST:parasol-db}:5432/${POSTGRESQL_DATABASE}
%prod.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS:parasol-kafka-kafka-bootstrap:9092}
```

## Database Configuration

### PostgreSQL Connection

The application connects to an external PostgreSQL 17 database:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=${POSTGRESQL_USER}
quarkus.datasource.password=${POSTGRESQL_PASSWORD}
quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST}:5432/${POSTGRESQL_DATABASE}
```

### Schema Management

```properties
# Recreates schema on startup (drops existing data!)
quarkus.hibernate-orm.database.generation=drop-and-create

# Loads initial data from this SQL file
quarkus.hibernate-orm.sql-load-script=import.sql
```

**⚠️ WARNING:** `drop-and-create` is suitable for development/demo environments only. For production, use:
- `update` - Updates schema without dropping data
- `validate` - Only validates schema matches entities

## Kafka Configuration

### Bootstrap Servers

Development and production use different Kafka clusters:

```properties
# Development (etx-app-dev namespace)
%dev.kafka.bootstrap.servers=parasol-kafka-kafka-bootstrap.etx-app-dev.svc.cluster.local:9092

# Production (different namespace or cluster)
%prod.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS:parasol-kafka-kafka-bootstrap:9092}
```

### Message Channels

The application has two Kafka channels:

**Incoming Channel (`emails-in`):**
- Consumes from `intake` topic
- Consumer group: `parasol-email-router` (or hostname if set)
- Auto-offset reset: `latest` (only read new messages)

**Outgoing Channel (`emails-out`):**
- Produces to `intake` topic
- Uses String serializer

```properties
# Consumer configuration
mp.messaging.incoming.emails-in.connector=smallrye-kafka
mp.messaging.incoming.emails-in.topic=intake
mp.messaging.incoming.emails-in.group.id=${HOSTNAME:parasol-email-router}

# Producer configuration
mp.messaging.outgoing.emails-out.connector=smallrye-kafka
mp.messaging.outgoing.emails-out.topic=intake
```

## Environment Variables Reference

| Variable | Development Default | Production Source | Description |
|----------|-------------------|------------------|-------------|
| `POSTGRESQL_HOST` | `parasol-db.etx-app-dev.svc.cluster.local` | `parasol-db-secret` | PostgreSQL hostname |
| `POSTGRESQL_DATABASE` | `parasol` | `parasol-db-secret` | Database name |
| `POSTGRESQL_USER` | `parasol` | `parasol-db-secret` | Database user |
| `POSTGRESQL_PASSWORD` | `parasol` | `parasol-db-secret` | Database password |
| `KAFKA_BOOTSTRAP_SERVERS` | `parasol-kafka-kafka-bootstrap.etx-app-dev.svc.cluster.local:9092` | ConfigMap/Deployment | Kafka bootstrap servers |
| `HOSTNAME` | Pod hostname | Kubernetes | Used for Kafka consumer group ID |

## Troubleshooting

### Connection Refused Errors

**Symptoms:**
```
Connection refused: parasol-db.etx-app-dev.svc.cluster.local:5432
```

**Cause:** External services not deployed or not ready.

**Solution:**
1. Verify services are running:
   ```bash
   oc get pods -l app=parasol-db -n etx-app-dev
   oc get pods -l strimzi.io/cluster=parasol-kafka -n etx-app-dev
   ```

2. Check service endpoints:
   ```bash
   oc get svc parasol-db parasol-kafka-kafka-bootstrap -n etx-app-dev
   ```

### Dev Services Still Starting

**Symptoms:**
```
Dev Services for default datasource (postgresql) started
```

**Cause:** Dev Services not disabled in configuration.

**Solution:** Verify these properties exist:
```properties
%dev.quarkus.datasource.devservices.enabled=false
%dev.quarkus.kafka.devservices.enabled=false
```

### Missing Environment Variables

**Symptoms:**
```
Could not find a default value for property POSTGRESQL_HOST
```

**Cause:** Environment variables not injected by DevSpaces devfile.

**Solution:**
1. Check devfile has the environment variables defined
2. Recreate workspace if devfile was updated after workspace creation
3. Manually export variables in terminal (temporary fix):
   ```bash
   export POSTGRESQL_HOST=parasol-db.etx-app-dev.svc.cluster.local
   export POSTGRESQL_DATABASE=parasol
   # ... etc
   ```

## Testing Configuration

### Verify Database Connection

```bash
# From DevSpaces terminal
psql -h $POSTGRESQL_HOST -U $POSTGRESQL_USER -d $POSTGRESQL_DATABASE -c '\conninfo'
```

### Verify Kafka Connection

```bash
# Test connectivity to Kafka bootstrap
nc -zv $(echo $KAFKA_BOOTSTRAP_SERVERS | cut -d: -f1) $(echo $KAFKA_BOOTSTRAP_SERVERS | cut -d: -f2)
```

### View Application Logs

```bash
# In DevSpaces - watch Quarkus dev mode output
./mvnw compile quarkus:dev

# In OpenShift - production deployment
oc logs -f deployment/parasol-app -n etx-app-dev
```

## References

- [Quarkus Configuration Profiles](https://quarkus.io/guides/config-reference#profiles)
- [Quarkus Datasource Configuration](https://quarkus.io/guides/datasource)
- [Quarkus Kafka Configuration](https://quarkus.io/guides/kafka)
- [Red Hat AMQ Streams Documentation](https://access.redhat.com/documentation/en-us/red_hat_amq_streams)
