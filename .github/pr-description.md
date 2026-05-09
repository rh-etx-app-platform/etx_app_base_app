## Summary

Configures the Parasol application to connect to **external cluster services** (PostgreSQL and Kafka) instead of using Quarkus Dev Services (Testcontainers/Podman).

This change aligns with the updated workshop lab flow where students deploy supporting services BEFORE creating their DevSpaces workspace.

## Problem Statement

The current `application.properties` configuration has several issues:

1. ❌ Does NOT disable Dev Services
2. ❌ No `%dev` profile configuration (development mode)
3. ❌ Database credentials are global (apply to both dev and prod)
4. ❌ In dev mode, Quarkus attempts to use Dev Services → fails with Podman/Kafka errors
5. ❌ Inconsistent with production deployment patterns

## Solution

Complete rewrite of `application.properties` with:

### ✅ Explicit Dev Services Disablement
```properties
%dev.quarkus.datasource.devservices.enabled=false
%dev.quarkus.kafka.devservices.enabled=false
```

### ✅ Development Profile (`%dev`)
Connects to external services in `etx-app-dev` namespace:
```properties
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST}:5432/${POSTGRESQL_DATABASE}
%dev.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS}
```

### ✅ Production Profile (`%prod`)
Connects to services via Kubernetes secrets:
```properties
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://${POSTGRESQL_HOST:parasol-db}:5432/${POSTGRESQL_DATABASE}
%prod.kafka.bootstrap.servers=${KAFKA_BOOTSTRAP_SERVERS:parasol-kafka-kafka-bootstrap:9092}
```

### ✅ Comprehensive Documentation
- Inline comments explaining each section
- `docs/CONFIGURATION.md` with troubleshooting guide
- Environment variables reference table
- Testing commands

## Changes Made

### 1. `src/main/resources/application.properties`
- ➕ Added `%dev` profile configuration for development
- ➕ Disabled Dev Services explicitly
- ➕ Added comprehensive inline comments
- 🔄 Updated `%prod` profile for consistency
- 📝 Documented environment variable expectations

### 2. `docs/CONFIGURATION.md` (NEW)
- ➕ Complete configuration guide
- ➕ Architecture diagram
- ➕ Environment variables reference table
- ➕ Troubleshooting section
- ➕ Testing commands

## Environment Variables

The DevSpaces `devfile.yaml` automatically injects these variables:

| Variable | Development Default | Description |
|----------|-------------------|-------------|
| `POSTGRESQL_HOST` | `parasol-db.etx-app-dev.svc.cluster.local` | PostgreSQL hostname |
| `POSTGRESQL_DATABASE` | `parasol` | Database name |
| `POSTGRESQL_USER` | `parasol` | Database username |
| `POSTGRESQL_PASSWORD` | `parasol` | Database password |
| `KAFKA_BOOTSTRAP_SERVERS` | `parasol-kafka-kafka-bootstrap.etx-app-dev.svc.cluster.local:9092` | Kafka bootstrap servers |

## Architecture

### Before (BROKEN ❌)
```
DevSpaces Workspace
├── Podman socket service
├── PostgreSQL container (Dev Services via Testcontainers)
└── Kafka container (FAILED - incompatible with Podman rootless)
```

### After (WORKING ✅)
```
etx-app-dev namespace
├── parasol-db (PostgreSQL 17 - Red Hat certified)
└── parasol-kafka (AMQ Streams 3.9.0)

DevSpaces Workspace
└── Quarkus app → connects via environment variables
```

## Benefits

### For Students
✅ **Focus on products/integrations** - Not on Quarkus configuration details  
✅ **Clone and run** - Works immediately without manual config  
✅ **Learn by reading** - Comprehensive comments explain each setting  
✅ **Consistent environment** - Dev matches production patterns  

### For Instructors
✅ **Fewer support requests** - No Testcontainers/Podman troubleshooting  
✅ **Predictable outcomes** - All students have identical configuration  
✅ **Time savings** - Students spend time on integration, not debugging config  

## Workshop Philosophy

> **ETX Workshop Goal:** Students should understand Red Hat products and their integrations, NOT the details of software development.

This configuration change supports that goal by:
- Pre-configuring Quarkus connection details
- Providing working defaults
- Including educational comments
- Eliminating configuration debugging time

Students can focus on:
- Deploying PostgreSQL and Kafka (products)
- Understanding service discovery (integration)
- Observing application behavior (outcomes)
- Building CI/CD pipelines (platform)

## Testing

### Manual Validation Checklist
- [ ] Clone repository
- [ ] Deploy supporting services (PostgreSQL + Kafka)
- [ ] Create DevSpaces workspace with updated devfile
- [ ] Run `./mvnw compile quarkus:dev`
- [ ] Verify NO Testcontainers errors
- [ ] Verify application connects to external PostgreSQL
- [ ] Verify application connects to external Kafka
- [ ] Application accessible on port 8080

### Expected Behavior

**✅ Success Indicators:**
```
Hibernate: create table if not exists ...
INFO [io.qua.sma.dep.processor] Configuring channel 'emails-in'
INFO [io.quarkus] Listening on: http://localhost:8080
```

**❌ Should NOT See:**
```
Dev Services for default datasource (postgresql) started
Previous attempts to find a Docker environment failed
Unix socket defined in DOCKER_HOST is not writable
```

## Related Changes

This PR is part of a coordinated update:

- **etx_app_showroom_content PR #18** - Lab documentation updates
  - Reorders lab workflow (Supporting Services → DevSpaces)
  - Adds PostgreSQL and Kafka deployment steps
  - Removes Dev Services/Podman configuration
  - Updates all devfile examples

**⚠️ IMPORTANT:** Both PRs should be merged together to maintain consistency.

## Migration Impact

### For Existing Student Workspaces
Students with active workspaces should:
1. Stop current Quarkus dev mode
2. Pull latest `main` branch
3. Verify DevSpaces devfile has updated environment variables
4. Restart Quarkus dev mode

### For New Students
No action needed - clone and follow updated lab instructions.

## Rollout Strategy

1. ✅ Merge etx_app_showroom_content PR #18 first (lab docs)
2. ✅ Merge this PR (application config)
3. ✅ Notify instructors of lab flow changes
4. ✅ Update any workshop materials/slides

## Files Changed

```
src/main/resources/
└── application.properties         (complete rewrite with %dev and %prod profiles)

docs/
└── CONFIGURATION.md               (new configuration guide)
```

## References

- [Quarkus Configuration Profiles](https://quarkus.io/guides/config-reference#profiles)
- [Quarkus Datasource Configuration](https://quarkus.io/guides/datasource)
- [Red Hat AMQ Streams Documentation](https://access.redhat.com/documentation/en-us/red_hat_amq_streams)
- Related PR: etx_app_showroom_content#18

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
