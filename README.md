# simple-postgres

Simple Helm chart for a single PostgreSQL instance on Kubernetes/OpenShift.

It intentionally uses a `Deployment` with `strategy: Recreate` and a single persistent volume. This is not HA and is intended for small internal/dev workloads.

## Install

```sh
helm upgrade --install pg . \
  --namespace postgres \
  --create-namespace \
  --set auth.password='change-this-password'
```

## OpenShift notes

- Default image: `quay.io/sclorg/postgresql-16-c9s`, which is designed for arbitrary UIDs.
- The chart does not set a fixed `runAsUser` or `fsGroup`, so OpenShift can assign values from the namespace SCC range.
- The default security context sets `runAsNonRoot`, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, and drops all Linux capabilities.

## Common values

```yaml
auth:
  username: techuser
  password: change-this-password
  database: app

initPermissions:
  enabled: true

persistence:
  size: 8Gi
  storageClassName: ""

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    memory: 512Mi
```

Use an existing secret:

```yaml
auth:
  existingSecret: postgres-auth
  usernameKey: username
  passwordKey: password
  databaseKey: database
```

Use an existing claim:

```yaml
persistence:
  enabled: true
  existingClaim: postgres-data
```

## Tech user privileges

By default the chart creates the application user as `techuser`. It also mounts a small SCLorg `postgresql-start/` script that ensures this user exists, sets its password, and grants ownership of the configured database and the `public` schema, plus `CREATE` privileges on that schema. This lets `techuser` create tables with the default credentials.
