# Changelog

This file documents all notable changes to StackV's pre-configured Keycloak Helm Chart. The release numbering
uses [semantic versioning](http://semver.org).

## 1.0.4

- Update to Keycloak 26.8.4, and pin the default image tag to `26` instead of the floating `next` tag, which was
  still on 26.6.2.

## 1.0.3

- Exclude realm dumps, site overrides, keystores and other local credential files from the packaged chart via
  `.helmignore`.
- Rewrite the README for the 1.x chart and correct the `values.yaml` parameter annotations, so `updateReadme.sh`
  generates the parameter tables again.

## 1.0.2

- Allows setting `JDK_JAVA_OPTIONS` for low-level configuration adjustments, such as mitigating Java4Shell
  (CVE-2026-114938) regardless of image.

## 1.0.1

- Pin the PostgreSQL subchart image by digest to avoid floating digest.
    - Note: verify the running instance's major version before ever changing this digest. See the comments in
      `values.yaml`.

## 1.0.0

- Major rewrite to leverage public Keycloak charting, and move away from the legacy Bitnami Keycloak chart.
- Add some additional support for deeper configuration, and provide better foundation for future expansion or review.

## 0.8.0

- Replace deprecated Bitnami postgresql subchart with direct provisioning.

## 0.7.1

- Adjust ingress pathing to match KC 17 API change.

## 0.7.0

- Test new KC version and templating.

## 0.6.5

- Make underlying PostgreSQL persist the PVC.

## 0.6.4

- Update custom ingress and issuer support.

## 0.6.3

- Patch fix for bitnami service naming truncation.

## 0.6.2

- Better templating for Bitnami config patch.

## 0.6.1

- Update Keycloak service away from LoadBalancer by default.

## 0.6.0

- Initial port of legacy chart. Uses a patched version of bitnami's 18.0.2 chart.
