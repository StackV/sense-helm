# Changelog

This file documents all notable changes to StackV's standalone Portal Helm Chart. The release numbering
uses [semantic versioning](http://semver.org).

## 0.3.0

- Updates to SENSE-O 26.12.0 by default. `image.tag` is now unset and follows the chart's `appVersion`
  instead of the floating `dev` tag. Set `image.tag: dev` to keep following development builds.

## 0.2.1

- Exclude local secrets, keystores, database dumps and site overrides from the published chart package.

## 0.2.0

- Initial release. Deploys the standalone SENSE Portal image (`quay.io/virnao/sense-portal`) as a single-replica
  Deployment with a Service and Ingress.
- The proxy allowlist (`ALLOWED_ORIGINS`) is always set from `portal.origin` and `proxy.allowedOrigins`, unless
  `proxy.unrestricted` is enabled.
- The container runs as a non-root user with a read-only root filesystem and no service account token.
