# k8s-apps

Flux GitOps registry for our Kubernetes cluster. This repo does **not** contain workloads — it declares *which* apps are deployed, from *where*, and *into which namespace*. Flux reconciles it continuously.

## How it works

```mermaid
flowchart LR
    R[infra repo<br/>Flux bootstrap] -->|Kustomization| A[this repo<br/>k8s-apps]
    A -->|GitRepository + Kustomization| B[app deployments repo<br/>e.g. GEWIS/abc-deployments]
    B -->|actual manifests| C[cluster namespace<br/>e.g. aurora-prod]
```

Each app directory contains a `source.yaml` (Flux `GitRepository` pointing at the app's deployments repo), a `kustomization.yaml` bundling it, and one directory per environment (`prod/`, `test/`):

| File | Purpose |
|---|---|
| `<env>/<env>.yaml` | Flux `Kustomization` (`prune: true`) and the `Namespace` it deploys into |
| `<env>/kustomization.yaml` | Bundles the above with the `components/app-namespace` component |

The namespace's name is the single source for everything else. The component reads it and sets the Flux object's `targetNamespace` (and `storageNamespace` for a `HelmRelease`), so do not set those by hand. From the same name, it creates per environment:

- a ServiceAccount in `flux-system`, named after the namespace, that Flux deploys the app as (`serviceAccountName`);
- the `app-deployer` Role and RoleBinding in the namespace, binding only that ServiceAccount;
- the `app-quota` ResourceQuota (requests only; no LoadBalancer or NodePort Services) and the `app-defaults` LimitRange (default requests for containers that set none);
- the label `gewis.nl/app-namespace: "true"` on the namespace.

App groups (`ABC/`, `CBC/`, `board/`, `misc/`) are listed in the root `kustomization.yaml`.

### Hostnames

In a labelled namespace, the cluster only admits IngressRoutes and Ingresses whose hosts are listed in the namespace's `gewis.nl/ingress-hosts` annotation (comma-separated, exact names; `*` allows any host). Without the annotation, no host is allowed. A route's match must be `Host(...)` combined with `&&`, or `Host(...) && (...)`; negation (`!`) and `HostRegexp` are refused. The external-dns `hostname` annotations are refused on Services, Ingresses and IngressRoutes. The policy itself lives in the infra repo: <https://gewis.github.io/infra/cluster/app-namespaces/>.

## Deploying / changing an app

### Sources

Every Flux source must point inside the GEWIS GitHub organization:

- `https://github.com/GEWIS/<name>-deployments` (or `ssh://git@github.com/GEWIS/<name>-deployments` / `git@github.com:GEWIS/<name>-deployments`)
- `https://gewis.github.io/...` for GEWIS-hosted Helm charts

Deployment manifests must live in a `GEWIS/*-deployments` repo, not in personal accounts, forks, or other organisations. If an app's code or upstream lives outside GEWIS, mirror what is needed into a GEWIS repo and deploy from there. This is enforced in CI by `.github/workflows/source-policy.yml`.

### Existing app
Edit the app's own deployments repo. This repo only needs changes if the source, branch, path, namespace or a hostname changes; a new hostname is refused until it is in the Namespace's `gewis.nl/ingress-hosts` annotation.

### New app
Create the app's deployment repo inside the GEWIS GitHub organization, then create a directory here with `source.yaml`, `kustomization.yaml` and a `prod/` directory (copy an existing one, e.g. `ABC/aurora/`), list the app's hostnames in the Namespace's `gewis.nl/ingress-hosts` annotation, register it in its group's `kustomization.yaml`, and ensure the Flux `Kustomization` points at a path containing a valid kustomization. The source must satisfy the [Sources](#sources) policy.

After merging the PR, the new application will automatically be picked up by Flux CD and be deployed.


## Secrets

Never commit plain `secret.yaml` (gitignored). Encrypt with kubeseal:

```sh
export SEALED_SECRETS_CERT="https://sealed-secrets.gewis.nl/v1/cert.pem"
kubeseal -n <namespace> -f secret.yaml -o yaml > sealed-secret.yaml
```

Commit only `sealed-secret.yaml`. Dev tooling (`kubeseal`, `kustomize`, `kubectl`) comes from the Nix flake via direnv.

## Renovate

Renovate tracks Flux sources and Kubernetes manifests (`renovate.json`) and opens PRs for image/manifest updates.
