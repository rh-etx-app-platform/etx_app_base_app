## Summary

Configures application to connect to external cluster services instead of using Quarkus Dev Services.

## Problem

Current application.properties:
- Does not disable Dev Services
- No development profile configuration
- Causes "Docker not found" errors in DevSpaces
- Inconsistent between development and production

## Solution

Update application.properties with:
- Explicit Dev Services disablement
- Development profile for external PostgreSQL and Kafka
- Production profile using Kubernetes secrets
- Environment variable placeholders

## Changes

**application.properties:**
```properties
# Disable Dev Services
%dev.quarkus.datasource.devservices.enabled=false
%dev.quarkus.kafka.devservices.enabled=false

# Development configuration
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST}:5432/${POSTGRESQL_DATABASE}
%dev.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS}

# Production configuration
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST}:5432/${POSTGRESQL_DATABASE}
%prod.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS}
```

**README.md:**
Added brief configuration section documenting external service connections.

## Environment Variables

DevSpaces devfile injects:
- POSTGRESQL_HOST
- POSTGRESQL_DATABASE
- POSTGRESQL_USER
- POSTGRESQL_PASSWORD
- KAFKA_BOOTSTRAP_SERVERS

## Result

Students clone repository, create devfile, run application. Works immediately without manual configuration or Testcontainers debugging.

## Related

This PR coordinates with etx_app_showroom_content PR #18. Both must be merged together.
