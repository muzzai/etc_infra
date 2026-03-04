# Project Guidelines

## Architecture

ArgoCD GitOps repo for Kubernetes cluster infrastructure. Structure:

- `apps/` — ArgoCD `Application` manifests (one per component)
- `manifests/<component>/` — Kubernetes manifests / Helm values per component

Components in this repo: **traefik**, **cert-manager**, **ingresses**.  
Already installed in cluster (managed elsewhere): argocd, grafana, victoria-metrics-cluster, victoria-logs-cluster, external-secrets-operator.

All monitored services live in namespace `monitoring`. ArgoCD is in `argocd`.

## Code Style

- YAML only. Use 2-space indentation, no tabs.
- All placeholder values are marked with `# TODO:` comments.
- Sensitive/private values (hostnames, domains) use argocd-vault-plugin (AVP) placeholders: `<path:secret/data/...#key>`.
- Helm-based components use multi-source ArgoCD Applications: chart from upstream repo + local `values.yaml` via `$values` ref.
- Plain manifests go into `manifests/<component>/` and are referenced by ArgoCD `source.path`.

## Build and Test

No build step. Validate manifests locally:

```bash
# Lint YAML
yamllint manifests/

# Validate Kubernetes manifests (requires kubeconform)
kubeconform -strict -kubernetes-version 1.30.0 manifests/
```

## Project Conventions

### ArgoCD Applications

- Each component gets its own `apps/<name>.yaml` with `syncPolicy.automated` enabled.
- For Helm charts, use **multi-source** pattern (see `apps/traefik.yaml` as reference): one source for the chart, one `ref: values` source pointing at this repo.
- Use `sync-wave` annotations to order dependencies (cert-manager before cert-manager-config before ingresses).
- Always set `CreateNamespace=true` in syncOptions for Helm-based apps.

### TLS Certificate Migration

Two-phase approach for reusing Let's Encrypt certificates across clusters:

1. **Phase 1 (import)**: `manifests/ingresses/tls-external-secret.yaml` pulls cert from HashiCorp Vault via External Secrets Operator.
2. **Phase 2 (managed)**: Replace with `manifests/ingresses/tls-certificate.yaml` to let cert-manager handle renewals.

See comments in `tls-external-secret.yaml` for the full migration workflow.

### Secrets

All secrets are sourced from HashiCorp Vault via External Secrets Operator. Never commit secret values. Use `ExternalSecret` resources pointing at Vault paths.

### argocd-vault-plugin (AVP)

Hostnames, domains, and other values that should not appear in the public repo use AVP placeholder syntax:
```
<path:secret/data/hosts#grafana>
```
AVP replaces these at ArgoCD sync time with values from Vault. ArgoCD Applications using AVP must include `source.plugin.name: argocd-vault-plugin`. See `apps/ingresses.yaml` for reference.

Vault path convention: `secret/data/hosts` with keys `grafana`, `vminsert`, `vlinsert`.

## Integration Points

- **HashiCorp Vault** — secret store for TLS certs and sensitive config, accessed via `ClusterSecretStore` named `vault-backend`
- **External Secrets Operator** — syncs Vault secrets into Kubernetes `Secret` objects
- **argocd-vault-plugin (AVP)** — injects Vault values into manifests at ArgoCD sync time (for hostnames and other values that cannot live in Secrets)
- **cert-manager** — manages TLS certificate lifecycle; `ClusterIssuer` uses Let's Encrypt with HTTP-01 challenge through Traefik
- **Traefik** — ingress controller; all `Ingress` resources use `ingressClassName: traefik`

## TODOs for Initial Setup

Grep for `# TODO:` across all files to find values that need to be filled in:
- Git repo URL in all `apps/*.yaml`
- Vault paths and ClusterSecretStore name in ExternalSecret
- Let's Encrypt email in ClusterIssuer
- Service names/ports — verify with `kubectl get svc -n monitoring`
- Hostnames are stored in Vault at `secret/data/hosts` (keys: `grafana`, `vminsert`, `vlinsert`) and injected via AVP
