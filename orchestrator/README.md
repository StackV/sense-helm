# SENSE Orchestrator

This chart installs the SENSE Orchestrator on a K8s cluster alongside an embedded MySQL server. For more detailed
instructions of how this chart can be used,
visit https://stackv.github.io/sense-docs/operator-guide/installation/kubernetes/.

## Upgrading to 2.3.0

Chart 2.3.0 moves the orchestrator to SENSE-O 26.12.0. The migration container runs six forward-only database migrations
on upgrade from 26.09, so back up the database first.

## Upgrading to 2.2.0

Chart 2.2.0 passes the credential store master key to the orchestrator as `SENSE_CRED_KEY`. The key is optional, but
without it the credential store is disabled, along with any features that depend on stored credentials. To enable it,
add a `cred-master-key` entry to the existing `global.credSecret` secret:

```sh
kubectl -n sense patch secret sense-cred --type merge \
    -p "{\"stringData\":{\"cred-master-key\":\"$(openssl rand -base64 32)\"}}"
```

Losing or changing it will make every stored credential unrecoverable and require a reset.

## Upgrading to 2.0.0

Chart 2.0.0 moves the bundled MySQL server from 5.7 to 9.7. **This is not an in-place upgrade.** MySQL only supports
upgrades between consecutive series, so a 9.7 server will not start against a 5.7 data directory. The data has to be
dumped and reloaded onto a fresh volume, and the application images must be able to authenticate with
`caching_sha2_password` (MySQL removed `mysql_native_password` in 8.4).

See [`../.claude/mysql_migrate.md`](../.claude/mysql_migrate.md) for the pre-flight checks and the migration steps.

## Configuration

In most cases you should be fine reviewing the variables established below from the full `values.yaml` as a base. Copy
this to a new file, `override.values.yaml`, and from there you can remove any unneeded fields that you plan on leaving
to their default values.

### Secrets

The orchestrator relies on a set of secrets that will need to be present before installing the chart. Example `kubectl`
commands can be found in `./bin/create_secrets.sh`. Remember to configure your override with the correct names if you
change the defaults.

- `.Values.global.credSecret` (Default `sense-cred`): Various passwords and credentials used by the orchestrator are set
  here, namely passwords for the database, client TLS and SMTP, and the optional credential store master key
  (`cred-master-key`). Without the master key, the credential store is disabled. It must be a base64-encoded 32-byte key
  (`openssl rand -base64 32`), kept stable across upgrades and backed up: losing or changing it makes every stored
  credential unrecoverable. See [Rotating the credential store master key](#rotating-the-credential-store-master-key)
  to replace it.
- `.Values.auth.clientSecret` (Default `sense-auth-cred`): The Keycloak connection details are stored here, required for
  securing the application and API.
- `.Values.tls.keystoreSecret` (Default `sense-keystores`): The orchestrator uses a JKS keystore to enable client-based
  TLS for supported RMs. These are stored in binary data at the `client.keystore` key.

### Rotating the credential store master key

A master key can carry a version, written as `<version>:<base64>`. A key without one is version 1. To rotate from
version 1 to version 2:

1. In the `global.credSecret` secret, set `cred-master-key` to `2:` followed by a new key from
   `openssl rand -base64 32`, and set `cred-master-key-previous` to `1:` followed by the old key. Separate multiple
   previous keys with commas.
2. Restart the orchestrator pod to load the new values.
3. As a system administrator, open the Credentials admin card in the portal and check that it shows the new version and
   the previous key as `LOADED`. Then click **Re-encrypt under current key**.
4. Once no stored credentials remain on the old version, remove `cred-master-key-previous` from the secret and restart
   the pod again. Keep a copy of the old key for as long as you keep database backups that need it.

### Initial archive seeding

An optional first-boot archive seed can initialize a pristine deployment from JSON archive files. Create an existing
Secret in the release namespace, naming each key with a `.json` suffix so the chart can stage it as an archive file:

```sh
kubectl create secret generic sense-archive-seed \
  --namespace sense \
  --from-file=00-settings.json=/path/to/settings.json \
  --from-file=10-drivers.json=/path/to/drivers.json
```

Enable seeding by referencing the Secret:

```yaml
archive:
  seeding:
    enabled: true
    source:
      type: secret
      name: sense-archive-seed
```

The source object must already exist in the target namespace. With the default empty `source.items`, every source key
whose name ends in `.json` is staged using its original name. Provide `source.items` to select source keys, add the
required `.json` suffix, or control lexical import order:

```yaml
archive:
  seeding:
    source:
      items:
        - key: settings
          path: 00-settings.json
        - key: drivers
          path: 10-drivers.json
```

The chart mounts the source only in a BusyBox init container, which copies its files into a memory-backed `emptyDir`.
The application receives only the staged directory, containing ordinary files rather than Kubernetes projected-volume
symlinks. The init container fails before application startup if the source contains no readable `.json` files.

Use a Secret for archives that contain credentials. A ConfigMap is supported only for non-sensitive archive data. Both
Kubernetes object types are limited to 1 MiB, so this mechanism is intended for small archive sets. Do not put archive
content in Helm values: Helm retains supplied values in release metadata.

Seeding runs only when the database is pristine. After a successful import, the application records a completion marker
and later Pod restarts or source updates do not reimport the archive. Updating the source object does not restart the
StatefulSet; before a successful seed, recreate the Pod after correcting a source. The archive import runs during
application startup, so configure `probes.startup.custom` for an unusually slow import. Keep the source object while
`archive.seeding.enabled` is true: the staging init container runs on every new Pod. After confirming a successful seed,
disable archive seeding in a Helm upgrade before deleting the source object.

## Installation

After creating the required secrets and configuring your override, run `helm install senseo . -f override.values.yaml`.

## Usage

Once ready, the Orchestrator should be accessible via the established ingress at an address similar to
`https://{{ingress.hostname or global.domain}}/StackV-web/portal/`.

If the ingress was disabled or is non-functional, you can access the orchestrator via port-forwarding with a command
like `kubectl port-forward svc/senseo-orchestrator 8282:8080`, which should make it available at
`http://localhost:8282/StackV-web/portal`.

Once you reach the web portal, you will be redirected to the configured Keycloak instance, where you may login and begin
using the orchestrator.

## Parameters

### Global Parameters

| Name                | Description                                                                                       | Value                 |
|---------------------|---------------------------------------------------------------------------------------------------|-----------------------|
| `global.nameSuffix` | A name to append to the Release Name.                                                             | `sense`               |
| `global.namespace`  | The target namespace.                                                                             | `sense`               |
| `global.mode`       | If set to 'test', enables CD test server behavior (seed/reset SQL DB with integration test data). | `prod`                |
| `global.domain`     | The host domain for the orchestrator.                                                             | `stackv.sense.es.net` |
| `global.credSecret` | Secret name for the chart's basic credentials.                                                    | `sense-cred`          |
| `extraObjects`      | Array of extra K8s manifests to deploy                                                            | `[]`                  |

### Orchestrator Parameters

| Name                                      | Description                                                                                                                                   | Value                               |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| `image.repository`                        | Orchestrator image.                                                                                                                           | `quay.io/virnao/sense-orchestrator` |
| `image.tag`                               | Image tag to pull. Defaults to the chart's `appVersion` if unset.                                                                             | `nil`                               |
| `image.pullSecrets`                       | Secrets for any private docker registry access.                                                                                               | `[]`                                |
| `auth.clientSecret`                       | The secret containing the Keycloak connection details.                                                                                        | `sense-auth-cred`                   |
| `auth.realm`                              | Keycloak realm. The orchestrator defaults to `StackV` if unset.                                                                               | `nil`                               |
| `auth.portalClient`                       | Public Keycloak client that portal users sign in with. The orchestrator defaults to `Portal` if unset.                                        | `nil`                               |
| `init.migration.enabled`                  | Whether to enable the automatic Flyway DB migration container.                                                                                | `true`                              |
| `init.migration.repository`               | Flyway DB migration tooling image.                                                                                                            | `quay.io/virnao/sense-db-migration` |
| `init.migration.tag`                      | An explicit override for the migration tooling tag.                                                                                           | `nil`                               |
| `init.migration.connectRetries`           | Times Flyway retries the initial database connection, once per second.                                                                        | `60`                                |
| `archive.seeding.enabled`                 | Whether to seed a pristine deployment from archive JSON files at first boot.                                                                  | `false`                             |
| `archive.seeding.mountPath`               | Directory where staged archive files are presented to the orchestrator.                                                                       | `/opt/sense/archive-import`         |
| `archive.seeding.source.type`             | Existing source object type; supported values are `secret` and `configMap`.                                                                   | `secret`                            |
| `archive.seeding.source.name`             | Existing Secret or ConfigMap name in the target namespace.                                                                                    | `nil`                               |
| `archive.seeding.source.items`            | Optional source key selection and filename mapping; empty stages all `.json` keys under their original names.                                 | `[]`                                |
| `archive.seeding.stagingImage.repository` | Archive staging init container image repository.                                                                                              | `busybox`                           |
| `archive.seeding.stagingImage.tag`        | Archive staging init container image tag.                                                                                                     | `1.37.0`                            |
| `archive.seeding.stagingImage.pullPolicy` | Archive staging init container image pull policy.                                                                                             | `IfNotPresent`                      |
| `java.memory`                             | JVM Memory maximum.                                                                                                                           | `8G`                                |
| `java.options`                            | Extra JVM options, passed as `JDK_JAVA_OPTIONS`.                                                                                              | `-XX:-UseBASE64Intrinsics`          |
| `resources.requests.cpu`                  | Orchestrator CPU request.                                                                                                                     | `1500m`                             |
| `resources.requests.memory`               | Orchestrator memory request.                                                                                                                  | `6Gi`                               |
| `resources.limits.cpu`                    | Orchestrator CPU limit.                                                                                                                       | `6000m`                             |
| `resources.limits.memory`                 | Orchestrator memory limit.                                                                                                                    | `24Gi`                              |
| `service.type`                            | Orchestrator service type.                                                                                                                    | `ClusterIP`                         |
| `service.ports.http`                      | Orchestrator HTTP port.                                                                                                                       | `8080`                              |
| `service.ports.https`                     | Orchestrator HTTPS port.                                                                                                                      | `8443`                              |
| `service.ports.debug.enabled`             | If set to `true`, will enable a set of debug and management ports.                                                                            | `false`                             |
| `service.ports.debug.consoleHttp`         | Wildfly HTTP port.                                                                                                                            | `9990`                              |
| `service.ports.debug.consoleHttps`        | Wildfly HTTPS port.                                                                                                                           | `9993`                              |
| `service.ports.debug.debugger`            | Wildfly debug port.                                                                                                                           | `8787`                              |
| `tls.passwordKey`                         | Key of the password for the orchestrator keystore files, found in `.global.credSecret`.                                                       | `tls-password`                      |
| `tls.keystoreSecret`                      | Name of Kubernetes secret for the orchestrator keystore files. If unset, the chart will automatically create a secret with an empty keystore. | `nil`                               |
| `credStore.masterKey`                     | Key name of the credential store master key, found in `.global.credSecret`. Must be a base64-encoded 32-byte key.                             | `cred-master-key`                   |
| `credStore.previousKeys`                  | Key name of the previous credential store master keys, found in `.global.credSecret`. Only needed while rotating.                             | `cred-master-key-previous`          |
| `probes.startup.enabled`                  | Whether to enable the default Orchestrator startup probe.                                                                                     | `true`                              |
| `probes.startup.custom`                   | A custom override for the Orchestrator startup probe.                                                                                         | `{}`                                |
| `probes.liveness.enabled`                 | Whether to enable the default Orchestrator liveness probe.                                                                                    | `true`                              |
| `probes.liveness.custom`                  | A custom override for the Orchestrator liveness probe.                                                                                        | `{}`                                |
| `probes.readiness.enabled`                | Whether to enable the default Orchestrator readiness probe.                                                                                   | `true`                              |
| `probes.readiness.custom`                 | A custom override for the Orchestrator readiness probe.                                                                                       | `{}`                                |
| `nodeSelector`                            | Orchestrator nodeSelector block.                                                                                                              | `{}`                                |
| `tolerations`                             | Orchestrator tolerations block.                                                                                                               | `[]`                                |
| `affinity`                                | Orchestrator affinity block.                                                                                                                  | `{}`                                |

### Network Parameters

| Name                               | Description                                                                                                        | Value                                            |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `ingress.enabled`                  | Whether to enable the Ingress resource.                                                                            | `true`                                           |
| `ingress.className`                | Ingress class override. Defaults to the cluster's default ingress class if unset.                                  | `nil`                                            |
| `ingress.hostname`                 | Explicit host to be used for the ingress. Defaults to the value of `global.domain` if unset.                       | `nil`                                            |
| `ingress.annotations`              | Any optional annotations for the Ingress.                                                                          | `nil`                                            |
| `ingress.tlsSecret`                | TLS secret name for ingress termination.                                                                           | `nil`                                            |
| `certmanager.enabled`              | Whether to enable the custom cert-manager Certificate resource.                                                    | `false`                                          |
| `certmanager.annotations`          | Any optional annotations for the Certificate.                                                                      | `nil`                                            |
| `certmanager.commonName`           | CN for the certificate. Defaults to the value of `global.domain` if unset.                                         | `nil`                                            |
| `certmanager.dnsNames`             | Optional list of DNS names, uris, emails, or IP addresses. Defaults to a list with `global.domain` if unset.       | `nil`                                            |
| `certmanager.issuerRef.group`      | The backing issuer group.                                                                                          | `cert-manager.io`                                |
| `certmanager.issuerRef.kind`       | The kind of issuer backing this request.                                                                           | `Issuer`                                         |
| `certmanager.issuerRef.name`       | Name of the Issuer resource. If the integrated Issuer is enabled, leave this blank to use its auto-generated name. | `nil`                                            |
| `certmanager.privateKey.algorithm` | The private key's encryption algorithm.                                                                            | `RSA`                                            |
| `certmanager.privateKey.encoding`  | The private key's encoding.                                                                                        | `PKCS1`                                          |
| `certmanager.privateKey.size`      | The private key's size.                                                                                            | `2048`                                           |
| `certmanager.duration`             | Lifetime of the certificate.                                                                                       | `2160h`                                          |
| `certmanager.renewBefore`          | Renewal timestamp for the certificate.                                                                             | `360h`                                           |
| `issuer.enabled`                   | Whether to enable the integrated cert-manager Issuer.                                                              | `false`                                          |
| `issuer.name`                      | Custom name for the Issuer. Defaults to a chart-generated name (such as `{release name}-sense-issuer` ) if unset.  | `nil`                                            |
| `issuer.privateKeySecret`          | Overrride for the Issuer private key secret name.                                                                  | `nil`                                            |
| `issuer.email`                     | Email metadata for the Issuer.                                                                                     | `example@gmail.com`                              |
| `issuer.server`                    | Issuing server.                                                                                                    | `https://acme-v02.api.letsencrypt.org/directory` |
| `issuer.solvers`                   | Override for the Issuer solvers.                                                                                   | `[]`                                             |

### MySQL Parameters

| Name                                  | Description                                                                                                                                     | Value            |
|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| `mysql.image.repository`              | MySQL image.                                                                                                                                    | `mysql`          |
| `mysql.image.tag`                     | MySQL image tag.                                                                                                                                | `9.7.1`          |
| `mysql.image.pullPolicy`              | MySQL image pull policy.                                                                                                                        | `IfNotPresent`   |
| `mysql.passwordKey`                   | Key of the password for the mysql database, found in `.global.credSecret`.                                                                      | `mysql-password` |
| `mysql.generatePVC`                   | If set to true, will generate a dynamic PVC. If set to false, pvcName should almost always be set.                                              | `true`           |
| `mysql.pvcName`                       | Override for the PVC name. Defaults to a chart-generated name (such as `{release name}-sense-mysql-pvc` ) if unset.                             | `nil`            |
| `mysql.pvcClass`                      | PVC class for the mysql persistence.                                                                                                            | `local-path`     |
| `mysql.pvcSize`                       | Size of the generated MySQL PVC.                                                                                                                | `20Gi`           |
| `mysql.terminationGracePeriodSeconds` | Shutdown grace period.                                                                                                                          | `120`            |
| `mysql.binlog.enabled`                | Whether to enable binary logging. MySQL enables this by default from 8.0 onward; on a single non-replicated node it only consumes volume space. | `false`          |
| `mysql.binlog.expireSeconds`          | Binary log retention, when `mysql.binlog.enabled` is true.                                                                                      | `604800`         |
| `mysql.charset`                       | Server default character set. MySQL 8.0+ defaults to `utf8mb4`, previous versions to `latin1`.                                                  | `nil`            |
| `mysql.collation`                     | Server default collation.                                                                                                                       | `nil`            |
| `mysql.resources.requests.cpu`        | MySQL CPU request.                                                                                                                              | `300m`           |
| `mysql.resources.requests.memory`     | MySQL memory request.                                                                                                                           | `1Gi`            |
| `mysql.resources.limits.cpu`          | MySQL CPU limit.                                                                                                                                | `1000m`          |
| `mysql.resources.limits.memory`       | MySQL memory limit.                                                                                                                             | `4Gi`            |
| `mysql.probes.startup.enabled`        | Whether to enable the default MySQL startup probe.                                                                                              | `true`           |
| `mysql.probes.startup.custom`         | A custom override for the MySQL startup probe.                                                                                                  | `{}`             |
| `mysql.probes.liveness.enabled`       | Whether to enable the default MySQL liveness probe.                                                                                             | `true`           |
| `mysql.probes.liveness.custom`        | A custom override for the MySQL liveness probe.                                                                                                 | `{}`             |
| `mysql.probes.readiness.enabled`      | Whether to enable the default MySQL readiness probe.                                                                                            | `true`           |
| `mysql.probes.readiness.custom`       | A custom override for the MySQL readiness probe.                                                                                                | `{}`             |
| `mysql.nodeSelector`                  | MySQL nodeSelector block.                                                                                                                       | `{}`             |
| `mysql.tolerations`                   | MySQL tolerations block.                                                                                                                        | `[]`             |
| `mysql.affinity`                      | MySQL affinity block.                                                                                                                           | `{}`             |

### SMTP Parameters

| Name               | Description                                                                                                         | Value                 |
|--------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------|
| `mail.host`        | Host of an external SMTP server for orchestrator notifications. Leave unchanged (smtp.office365.com) if not in-use. | `smtp.office365.com`  |
| `mail.port`        | Port of the above SMTP server. Leave unchanged (587) even if not in-use.                                            | `587`                 |
| `mail.username`    | Username to connect to the above SMTP server.                                                                       | `example@outlook.com` |
| `mail.passwordKey` | Key of the password for the mail authentication, found in `.global.credSecret`.                                     | `mail-password`       |

## More Info

See the main SENSE repo [here](https://github.com/esnet/StackV).
