# SENSE Keycloak

This chart installs the Keycloak SSO server for the SENSE Orchestrator on a K8s cluster, with the SENSE login theme,
the `StackV` realm, and an embedded PostgreSQL server. It configures the
[codecentric `keycloakx`](https://github.com/codecentric/helm-charts/tree/master/charts/keycloakx) and
[Bitnami `postgresql`](https://artifacthub.io/packages/helm/bitnami/postgresql) subcharts, and adds its own Ingress and
optional cert-manager Issuer. For the full SENSE installation guide, visit
https://stackv.github.io/sense-docs/operator-guide/installation/kubernetes/.

## Prerequisites

### Image and realm

The default image, `quay.io/virnao/sense-keycloak`, is a private SENSE build that contains the login theme and the
`StackV` realm export. Pulling it requires registry credentials: create a pull secret and list it in
`keycloakx.imagePullSecrets`. The default tag, `next`, floats and is pulled on every start; set `keycloakx.image.tag`
to a fixed tag for reproducible deployments.

The chart starts Keycloak with `--import-realm`, which creates `StackV` from `/opt/keycloak/data/import` only when the
realm does not exist in the database yet. Later starts ignore the import file, so changes to the realm must be made in
Keycloak itself. Rotate any client, identity-provider and signing-key credentials that came with the imported realm
after the first start.

To use another image, supply the realm export from a Secret instead. Realm exports contain credentials and private
keys, so never place them in a ConfigMap or in values:

```sh
kubectl -n sense create secret generic sense-kc-realm --from-file=StackV-realm.json=/path/to/StackV-realm.json
```

```yaml
keycloakx:
  image:
    repository: <registry>/<keycloak-image>
    tag: <tag>
  extraVolumes: |
    - name: realm-import
      secret:
        secretName: sense-kc-realm
  extraVolumeMounts: |
    - name: realm-import
      mountPath: /opt/keycloak/data/import
      readOnly: true
```

### Secrets

The chart expects two existing secrets. Example `kubectl` commands are in `./bin/create_secrets.sh`, which takes the
release name as its argument and creates the secrets in the current namespace of your `kubectl` context.

- `{{ .Release.Name }}-auth`, or the name in `keycloakx.existingAuthSecret`: the `admin-password` key sets the password
  of the bootstrap administrator, `tempadmin`. After the first login, create a permanent administrator and remove
  `tempadmin`.
- `{{ .Release.Name }}-psql-auth`: the `password` key is the Keycloak database user's password and `admin-password` is
  the PostgreSQL superuser's password. Both subcharts read this secret.

### Release-specific values

`keycloakx` does not template its database values, so three values must be set to match the release name. The defaults
only work for a release named `keycloak`. For a release named `sense-kc`:

```yaml
postgresql:
  auth:
    existingSecret: sense-kc-psql-auth
keycloakx:
  database:
    hostname: sense-kc-postgresql
    existingSecret: sense-kc-psql-auth
```

## Configuration

In most cases you should be fine reviewing the variables established below from the full `values.yaml` as a base. Copy
this to a new file, `override.yaml`, and from there you can remove any unneeded fields that you plan on leaving to
their default values. At a minimum, set `global.domain` (or the Ingress hostnames) and the release-specific values
above.

### Ingress

The chart's Ingress is disabled by default; set `ingress.enabled` to create it. It serves two hostnames from one TLS
secret, `ingress.tlsSecret`:

- `ingress.adminHostname` (default `keycloak-admin.{{ .Values.global.domain }}`) routes all paths, including the admin
  console. Restrict who can reach it according to your cluster's policy.
- `ingress.authHostname` (default `auth.{{ .Values.global.domain }}`) routes only `/realms/StackV/`,
  `/admin/realms/StackV/` and `/resources/`. This is the hostname the orchestrator uses: set it as the `host` key of
  the orchestrator's `auth.clientSecret` Secret. Set `ingress.authHostname` to an empty value to omit it.

To issue the certificate with cert-manager, either add an issuer annotation under `ingress.annotations`, or set
`issuer.enabled` to create an ACME Issuer named `{{ .Release.Name }}-issuer`, which the Ingress then references. The
Issuer's default solver is HTTP-01 through the `traefik` ingress class; set `issuer.solvers` to change it.

### Environment

`keycloakx.extraEnv` is a single templated string, so overriding it replaces every variable it sets. Copy the full
default from `values.yaml` and edit that copy. It sets:

- `KC_BOOTSTRAP_ADMIN_USERNAME` and `KC_BOOTSTRAP_ADMIN_PASSWORD`, the bootstrap administrator described above;
- `KC_PROXY_HEADERS=xforwarded` and `KC_HTTP_MANAGEMENT_SCHEME=http`, for running behind the Ingress;
- `JAVA_OPTS_APPEND`, the JVM heap size;
- `JDK_JAVA_OPTIONS=-XX:-UseBASE64Intrinsics`, the Java4Shell (CVE-2026-114938) mitigation. Keep it when overriding
  `extraEnv`.

## Installation

After creating the secrets and configuring your override, install the chart from the SENSE Helm repository:

```sh
helm -n sense install sense-kc sense-helm/sense-keycloak --version <version> -f override.yaml
```

To install from a checkout instead, run `helm dependency build keycloak` and install the `keycloak` directory.

## Usage

Once ready, the admin console is available at `https://<adminHostname>/admin/`, where you can sign in as `tempadmin`.
The orchestrator authenticates against `https://<authHostname>/realms/StackV/`.

If the Ingress is disabled or not working, port-forward the Keycloak service and open `http://localhost:8080/admin/`:

```sh
kubectl -n sense port-forward svc/sense-kc-keycloakx-http 8080:80
```

## Realm export

For an offline Keycloak realm export, use [`bin/export/export_realm.sh`](bin/export/README.md). The export briefly
scales Keycloak down while leaving PostgreSQL running, and writes the sensitive result to the ignored
`keycloak/bin/dumps/` directory unless `--output-dir` is set. The script expects the StatefulSet
`keycloak-keycloakx`, that is, a release named `keycloak`.

Realm exports contain credentials and private keys. Store them securely, and never commit them or place them in the
chart directory outside `bin/dumps/`, which `.helmignore` excludes from packages.

## Parameters

### Global Parameters

| Name            | Description                                                                                         | Value            |
|-----------------|-----------------------------------------------------------------------------------------------------|------------------|
| `global.domain` | The host domain, used for the default Ingress hostnames such as `auth.{{ .Values.global.domain }}`. | `example.es.net` |

### Common Parameters

| Name                | Description                      | Value |
|---------------------|----------------------------------|-------|
| `namespaceOverride` | Override for the Helm namespace. | `nil` |
| `nameOverride`      | Override for the Chart name.     | `nil` |

### PostgreSQL Subchart Parameters

| Name                                           | Description                                                                             | Value                                                                     |
|------------------------------------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `postgresql.enabled`                           | Whether to enable the included postgres deployment.                                     | `true`                                                                    |
| `postgresql.image.digest`                      | Pinned digest for the PostgreSQL image. Overrides the subchart's floating `latest` tag. | `sha256:db2312d9b243afa8c3b3f5496e478d17d0dff9791d06f3b93b9567abd86ae92f` |
| `postgresql.auth.database`                     | The cluster init database name.                                                         | `keycloak`                                                                |
| `postgresql.auth.username`                     | The database user created for Keycloak.                                                 | `keycloak`                                                                |
| `postgresql.auth.existingSecret`               | Secret used to initialize the postgres user passwords.                                  | `keycloak-psql-auth`                                                      |
| `postgresql.auth.secretKeys.adminPasswordKey`  | Key in `existingSecret` holding the postgres superuser password.                        | `admin-password`                                                          |
| `postgresql.auth.secretKeys.userPasswordKey`   | Key in `existingSecret` holding the Keycloak database user password.                    | `password`                                                                |
| `postgresql.primary.persistence.enabled`       | Whether to persist the PostgreSQL data in a PVC.                                        | `true`                                                                    |
| `postgresql.primary.persistence.storageClass`  | PVC storage class for the PSQL persistence.                                             | `local-path`                                                              |
| `postgresql.primary.persistence.existingClaim` | Use an existing PVC instead of creating one.                                            | `""`                                                                      |
| `postgresql.primary.startupProbe.enabled`      | Whether to enable the PostgreSQL startup probe.                                         | `true`                                                                    |
| `postgresql.primary.livenessProbe.enabled`     | Whether to enable the PostgreSQL liveness probe.                                        | `true`                                                                    |
| `postgresql.primary.readinessProbe.enabled`    | Whether to enable the PostgreSQL readiness probe.                                       | `true`                                                                    |
| `postgresql.primary.resources.requests.cpu`    | PostgreSQL CPU request.                                                                 | `300m`                                                                    |
| `postgresql.primary.resources.requests.memory` | PostgreSQL memory request.                                                              | `512Mi`                                                                   |
| `postgresql.primary.resources.limits.cpu`      | PostgreSQL CPU limit.                                                                   | `700m`                                                                    |
| `postgresql.primary.resources.limits.memory`   | PostgreSQL memory limit.                                                                | `2Gi`                                                                     |
| `postgresql.primary.nodeSelector`              | PSQL nodeSelector block.                                                                | `{}`                                                                      |
| `postgresql.primary.tolerations`               | PSQL tolerations block.                                                                 | `[]`                                                                      |
| `postgresql.primary.affinity`                  | PSQL affinity block.                                                                    | `{}`                                                                      |

### Keycloak Subchart Parameters

| Name                                   | Description                                                                                    | Value                                                                            |
|----------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| `keycloakx.enabled`                    | Whether to enable the Keycloak deployment.                                                     | `true`                                                                           |
| `keycloakx.image.repository`           | Keycloak image repository. The default SENSE image is private and includes the `StackV` realm. | `quay.io/virnao/sense-keycloak`                                                  |
| `keycloakx.image.tag`                  | Keycloak image tag. Overrides the subchart default, the chart appVersion.                      | `next`                                                                           |
| `keycloakx.imagePullSecrets`           | Image pull secrets for the Keycloak deployment.                                                | `[]`                                                                             |
| `keycloakx.dbchecker.enabled`          | Whether to wait for the database before starting Keycloak.                                     | `true`                                                                           |
| `keycloakx.http.relativePath`          | Keycloak HTTP relative path. The ingress routes assume `/`.                                    | `/`                                                                              |
| `keycloakx.database.hostname`          | Database address.                                                                              | `keycloak-postgresql`                                                            |
| `keycloakx.database.port`              | Database port.                                                                                 | `5432`                                                                           |
| `keycloakx.database.database`          | Database name.                                                                                 | `keycloak`                                                                       |
| `keycloakx.database.user`              | Database user.                                                                                 | `keycloak`                                                                       |
| `keycloakx.database.existingSecret`    | Secret holding the database user password.                                                     | `keycloak-psql-auth`                                                             |
| `keycloakx.database.existingSecretKey` | Key in `existingSecret` holding the database user password.                                    | `password`                                                                       |
| `keycloakx.existingAuthSecret`         | Name of an existing secret holding the bootstrap admin credentials (key `admin-password`).     | `nil`                                                                            |
| `keycloakx.command`                    | Keycloak container command.                                                                    | `["/opt/keycloak/bin/kc.sh","--verbose","start","--hostname-strict=false"]`      |
| `keycloakx.args`                       | Keycloak start arguments. `--import-realm` creates the realm only when it does not exist yet.  | `["--import-realm","--features=preview,admin-fine-grained-authz:v1,scripts:v1"]` |
| `keycloakx.resources.requests.cpu`     | Keycloak CPU request.                                                                          | `500m`                                                                           |
| `keycloakx.resources.requests.memory`  | Keycloak memory request.                                                                       | `1024Mi`                                                                         |
| `keycloakx.resources.limits.cpu`       | Keycloak CPU limit.                                                                            | `2000m`                                                                          |
| `keycloakx.resources.limits.memory`    | Keycloak memory limit.                                                                         | `4024Mi`                                                                         |

### Custom Ingress Parameters

| Name                    | Description                                                                             | Value                                            |
|-------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------------|
| `ingress.enabled`       | Whether to enable the custom Ingress resource.                                          | `false`                                          |
| `ingress.className`     | The Ingress class.                                                                      | `traefik`                                        |
| `ingress.annotations`   | A dict of additional annotations, such as cert-manager Issuers.                         | `{}`                                             |
| `ingress.adminHostname` | The hostname for the main and unfiltered admin endpoint. Can be templated.              | `keycloak-admin.{{ .Values.global.domain }}`     |
| `ingress.authHostname`  | The hostname for the limited auth endpoint, used by the Orchestrator. Can be templated. | `auth.{{ .Values.global.domain }}`               |
| `ingress.tlsSecret`     | Secret for the TLS credentials. Can be templated.                                       | `{{ .Release.Name }}-tls-keycloak`               |
| `issuer.enabled`        | Whether to enable the integrated cert-manager Issuer.                                   | `false`                                          |
| `issuer.name`           | Override for the Issuer name.                                                           | `nil`                                            |
| `issuer.email`          | Email metadata for the Issuer.                                                          | `example@gmail.com`                              |
| `issuer.server`         | Issuing server.                                                                         | `https://acme-v02.api.letsencrypt.org/directory` |
| `issuer.solvers`        | Override for the Issuer solvers.                                                        | `[]`                                             |
