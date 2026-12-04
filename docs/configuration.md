# Configuration

Valkey configured through the upstream [Bitnami Valkey chart](https://github.com/bitnami/charts/tree/main/bitnami/valkey) as well as a UDS configuration chart that supports the following:

## Table of Contents

- [Package Signature Verification](#package-signature-verification)
- [Zarf Values](#zarf-values)
- [Test Bundle Configuration](#test-bundle-configuration)
- [Networking](#networking)
- [Cross-Namespace Password](#cross-namespace-password)
- [Redis URI Output](#redis-uri-output)
- [High Availability](#high-availability)

## Package Signature Verification

See [Verify a Package](../README.md#verify-a-package) in the README for the first signed releases and package source paths. Replace `<version>` and `<flavor>` with your package version and flavor. For signed releases, configure the settings below to avoid signature verification failures during bundle creation.

### CLI Next — `bundle.uds.hcl`

```hcl
package "valkey" {
  source = "oci://ghcr.io/uds-packages/valkey:<version>-<flavor>"

  signature_verification {
    keyless {
      certificate_identity    = "https://github.com/uds-packages/valkey/.github/workflows/release.yaml@refs/heads/main"
      certificate_oidc_issuer = "https://token.actions.githubusercontent.com"
    }
  }
}
```

### Classic — `uds-bundle.yaml`

```yaml
packages:
  - name: valkey
    repository: ghcr.io/uds-packages/valkey
    ref: <version>-<flavor>
    keylessVerification:
      certificateIdentity: https://github.com/uds-packages/valkey/.github/workflows/release.yaml@refs/heads/main
      certificateOIDCIssuer: https://token.actions.githubusercontent.com
```

## Zarf Values

This package supports deploy-time [Zarf Values](https://docs.defenseunicorns.com/core/concepts/configuration--packaging/package-values/). Supply a values file with `uds zarf package deploy --values <file>` or individual settings with `--set-values`.

Use `uds-valkey-config` for the local UDS configuration chart (mesh mode, network-policy rules, cross-namespace password copy, and replicated-node network resources) and `valkey` for supported upstream Valkey settings such as architecture, persistence, resources, scheduling, and TLS Secret references. Values are merged over the package and flavor defaults; existing UDS bundle overrides continue to work.

Package-managed images, workload security, injected containers, network services, and authentication are intentionally unavailable. Valkey continues to use the package-generated `valkey-password` Secret so the `copyPassword` and optional `REDIS_URI` component stay reliable.

```yaml
uds-valkey-config:
  replicas: 3
valkey:
  architecture: replication
  sentinel:
    enabled: true
```

## Test Bundle Configuration

Tasks default to `NEXT_MODE=true` and use [`bundle/bundle.uds.hcl`](../bundle/bundle.uds.hcl).
Set package values in [`bundle/values`](../bundle/values).

Set Next variables and options in [`bundle/config.uds.hcl`](../bundle/config.uds.hcl).

## Networking

Network policies are controlled via the `uds-valkey-config` chart and follow [similar networking patterns as the Reference Package](https://github.com/uds-packages/reference-package/blob/main/docs/networking-patterns.md).  Because Valkey does not interact with external resources like databases or object storage it only implements `additionalNetworkAllow` networking for the `valkey` namespace:

- `additionalNetworkAllow`: sets custom network policies for the `valkey` namespace (i.e. to allow clients like GitLab to connect)

## Cross-Namespace Password

Valkey is currently configured to expect a single user or workload to be using it - to enable this workload to exist in another namespace without needing elevated permissions itself, the `uds-valkey-config` chart supports the following keys to place the Valkey password in another namespace:

- `copyPassword.enabled`: enables the copying of the Valkey password secret to another namespace
- `copyPassword.namespace`: the namespace to copy the Kubernetes secret into
- `copyPassword.secretName`: the name to give the Kubernetes secret in the other namespace
- `copyPassword.secretKey`: the key to place the password under within the Kubernetes secret

## Redis URI Output

The optional `valkey-redis-uri-output` component reads the `valkey-password`
Secret and sets the deployment value `REDIS_URI`. A later templated action in
the same deployment can access the output as `{{ .Values.REDIS_URI }}`.
Treat the output as a credential because it contains the Valkey password. It automatically detects whether the deployment is standalone or HA by checking for the presence of the `valkey-primary` service, and constructs the URI accordingly:

- Standalone: `redis://:<password>@valkey-primary.valkey.svc.cluster.local:6379`
- HA/Sentinel: `redis://:<password>@valkey.valkey.svc.cluster.local:6379`

## High Availability

The default Valkey configuration is a single read/write node, which is sufficient for most use cases. For example, GitLab recommends a single-node architecture even in [their 2,000 user reference architecture](https://docs.gitlab.com/ee/administration/reference_architectures/2k_users.html). They only suggest replication starting with [their 3000 user reference architecture](https://docs.gitlab.com/ee/administration/reference_architectures/3k_users.html) (note that the pages linked refer to Redis, for which Valkey is a drop-in replacement). For scenarios requiring higher availability, this package also supports a replicated architecture.

### Configuration Changes

Set the following package values to enable replication with Sentinel, as shown in the
[replicated test values](../bundle/values/valkey-replicated-w-sentinel.yaml):

```yaml
uds-valkey-config:
  replicas: 3
  additionalNetworkAllow:
    - direction: Ingress
      selector:
        app.kubernetes.io/name: valkey
      remoteNamespace: <your application's namespace>
      remoteSelector:
        app: <your application's UDS Package app name>
      port: 26379
      description: "Ingress from your application to Sentinel"
valkey:
  architecture: replication
  sentinel:
    enabled: true
```

Keep the client's existing ingress rule for port `6379` alongside the Sentinel rule.
The `replicas` value defaults to zero for standalone deployments to avoid creating clustering network policies.

### Impacts

This high-availability configuration will result in a few changes, some obvious, some less obvious:

1. The single `valkey-primary` pod will be replaced by pods named `valkey-node-0`, `valkey-node-1`, and so on per the requested number of `replicas`.
2. Every `valkey-node` pod will now includes a Sentinel sidecar. It is accessed by contacting the valkey service at the Sentinel port `26379` rather than the read/write port `6379`. It can also be accessed headlessly at `valkey-node-0.valkey-headless.<valkey namespace>.svc.cluster.local:26379`.
3. As may be guessed from those two changes, the valkey service name also changes from `valkey-primary.<valkey namespace>.svc.cluster.local` to, depending on your use-case:

    - `valkey.<valkey namespace>.svc.cluster.local:26379` or the headless pod addresses if trying to access a Sentinel.
    - `valkey.<valkey namespace>.svc.cluster.local:6379` if trying to _read_ data.
    - `valkey-node-<?>.valkey-headless.<valkey namespace>.svc.cluster.local:6379` if trying to _write_ data as given by asking a Sentinel for the primary node's address.

      > Note the `<?>` in that address. The write node (called the Primary node) is only known by asking a Sentinel for the address and can change dynamically. Calling the sentinel to know where the primary node is should be handled by the calling application and so not relevant to most bundle development. If a Redis-ready application is given the address of the Sentinel service and the _read_ service that should be enough. For further clarity, see the Redis or Valkey documentation and review the tests for this application package where the Valkey CLI is used to communicate with both the standalone and replicated instances defined in the test bundle.

### Alternative: Replication without Sentinel

If the `sentinel.enabled` value above is set to `false` then one node will be the primary, the others read-replicas, and valkey will be unable to recover from the loss of that primary node. This is not recommended. The write node address will also need to be given at deploy-time to client applications. This configuration should be entirely possible with minimal if any changes to the UDS Package but is an exercise left to the reader.
