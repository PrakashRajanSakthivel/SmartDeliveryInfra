# SmartDelivery — Infrastructure

> ⚠️ **Status:** the live cluster is offline while I rebuild it from the [migration runbook](docs/REPO_VS_CLUSTER_AUDIT.md#migration-runbook-new-provider). The public API is down until then; the code, manifests and write-ups here are current.

Kubernetes infrastructure for the [SmartDelivery](https://github.com/PrakashRajanSakthivel/SmartDelivery) microservices showcase: five .NET 10 services on a self-managed two-node k3s cluster (Hetzner), behind an Istio service mesh, with a full observability stack, GitHub Actions CI/CD and documented chaos testing.

Public API: `https://smartdeliveryapi.rajanhub.com` (Cloudflare → Istio IngressGateway, TLS with a Cloudflare Origin Certificate).

## Architecture

```
Cloudflare → Istio IngressGateway → 5 .NET 10 microservices (Istio sidecar mesh) → Azure SQL (one DB per service)
                                          ↓
                              Prometheus · Grafana · Jaeger · Kiali
                                          ↓
                              Elasticsearch · Kibana (logging namespace)
```

**Cluster:** k3s v1.33.3 · two Hetzner CX22 nodes: `sd-master` (server) + `sd-worker-0` (agent) on a private network
**Istio:** 1.25.2 · individual Helm charts · sidecars on all services, mTLS in permissive mode
**Data:** Azure SQL per service (auto-pause; readiness probes hit `/ping` so idle DBs can sleep)
**Front end:** Angular, deployed to Azure Static Web Apps
**Observability:** Istio-bundled Prometheus + Grafana + Jaeger + Kiali · kube-state-metrics · node-exporter

## Repository Layout

| Path | Purpose |
|---|---|
| `release/` | kubectl-apply manifests — namespaces, deployments, HPAs, configmaps |
| `Smart/` | Helm values files for all components (reflects live cluster state) |
| `base/` | CI deployer RBAC (`gha.yaml`), kubeconfig composer (`compose.ps1`), Hetzner firewall scripts, nginx config |
| `.github/workflows/` | Per-service build and release workflows, DB migration pipeline, front-end build |
| `issues-resolved/` | Root-cause write-ups of real incidents |
| `docs/` | Infra spec, observability, CI/CD spec, change tracker, chaos testing, worker-node setup, roadmap |

## Before You Deploy

Two placeholders must be filled in before applying manifests:

**1. JWT Secret Key** — used by all 5 services to sign authentication tokens.
Replace `__JWT_SECRET_KEY__` in each `release/<Service>/*-configmap.yaml` with a strong random string (minimum 32 characters):

```bash
# Generate one:
openssl rand -base64 32
```

**2. Image pull secret** — required to pull images from GHCR.
Edit `release/image-pull-secret.yaml` with your registry credentials, then apply it locally (never commit the real values):

```bash
kubectl create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  -n smartdelivery --dry-run=client -o yaml > release/image-pull-secret.yaml
```

## Deploy (new cluster)

See the full ordered runbook in [docs/REPO_VS_CLUSTER_AUDIT.md](docs/REPO_VS_CLUSTER_AUDIT.md#migration-runbook-new-provider).

Quick summary:
```bash
# 1. Istio
helm install istio-base istio/base -n istio-system --create-namespace -f Smart/istio-base-values.yaml
helm install istiod istio/istiod -n istio-system -f Smart/istiod-values.yaml
helm install istio-ingressgateway istio/gateway -n istio-system -f Smart/gateway-values.yaml

# 2. Observability addons
kubectl apply -f Smart/istio-addons.yaml

# 3. Services
kubectl apply -f release/namespace.yaml
kubectl apply -f release/image-pull-secret.yaml   # fill in real creds first
kubectl apply -f release/AuthService/
kubectl apply -f release/CartService/
kubectl apply -f release/OrderService/
kubectl apply -f release/PaymentService/
kubectl apply -f release/RestaurentService/

# 4. Logging
kubectl apply -f release/logging/namespace.yaml
kubectl apply -f release/logging/elasticsearch-pv.yaml   # hostPath on Hetzner Volume
kubectl apply -f release/logging/elasticsearch-pvc.yaml
kubectl apply -f release/logging/elasticsearch.yaml
kubectl apply -f release/logging/kibana.yaml

# 5. Cluster observability (Helm)
helm install kube-state-metrics prometheus-community/kube-state-metrics -n kube-system -f Smart/kube-state-metrics-values.yaml
helm install node-exporter prometheus-community/prometheus-node-exporter -n kube-system -f Smart/node-exporter-values.yaml
helm install headlamp headlamp/headlamp -n kube-system -f Smart/headlamp-values.yaml
```

## CI/CD

Workflows live in `.github/workflows/` and are run manually (`workflow_dispatch`), choosing the SmartDelivery branch to build:

1. **Build** (`build-<service>.yml` → `build-service-reusable.yml`): `dotnet publish` on .NET 10, Docker image pushed to GHCR, tagged with the run ID.
2. **Release** (`release-<service>.yml` → `release-service-reusable.yml`): opens the Hetzner firewall for the runner, applies the ConfigMap and Deployment with the exact image from a successful build, then closes the firewall. Releases are serialised, and a release fails rather than deploying `:latest` or a placeholder JWT key.
3. **Database migrations** (`database-migration-pipeline.yml`): applies EF Core migrations per service to Azure SQL.
4. **Front end** (`build-frontend.yml`): builds the Angular app and deploys it to Azure Static Web Apps.

The deployer identity is the `gha-deployer` service account defined in `base/gha.yaml`. To mint its kubeconfig and store it as the `KUBECONFIG` secret without writing it to disk:
```powershell
./base/compose.ps1 -SetSecret
```
Other secrets used: `GHCR_PAT`, `JWT_SECRET_KEY`, `HCLOUD_TOKEN`, `FIREWALL_ID`, `AZURE_CREDENTIALS`, `AZURE_RESOURCE_GROUP`, `AZURE_SQL_SERVER`, `AZURE_STATIC_WEB_APPS_API_TOKEN` and one `*_DB_CONNECTION_STRING` per service. See [docs/TECH_SPEC_CICD.md](docs/TECH_SPEC_CICD.md).

## Documentation

| Document | Purpose |
|---|---|
| [docs/INFRA_SPEC.md](docs/INFRA_SPEC.md) | Node resources, namespace layout, component versions |
| [docs/OBSERVABILITY_ARCH.md](docs/OBSERVABILITY_ARCH.md) | Metric collection flow, Prometheus scrape topology, Grafana dashboards |
| [docs/REPO_VS_CLUSTER_AUDIT.md](docs/REPO_VS_CLUSTER_AUDIT.md) | Live cluster vs repo diff, migration runbook |
| [docs/TECH_SPEC_CICD.md](docs/TECH_SPEC_CICD.md) | CI/CD pipeline specification |
| [docs/WORKER_NODE_SETUP.md](docs/WORKER_NODE_SETUP.md) | Adding `sd-worker-0` to the cluster |
| [docs/CHAOS_TESTING.md](docs/CHAOS_TESTING.md) | Istio fault-injection experiments and results |
| [docs/CHANGE_TRACKER.md](docs/CHANGE_TRACKER.md) | Log of infrastructure changes and the reasons for them |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Scale-out, load testing, chaos testing, alerting |
| [SmartDelivery README](https://github.com/PrakashRajanSakthivel/SmartDelivery#readme) | Application architecture and APIs |

## Resolved Incidents

| Incident | Root cause |
|---|---|
| [Istio VirtualService rewrite ignored](issues-resolved/istio-virtualservice-rewrite-ignored.md) | Prefix `/orderservice` + rewrite `/` produced `//api/...`, which Kestrel did not route (404); found in Envoy's live `config_dump` |
| [Port 80 blocked](issues-resolved/port80-traefik-hostport-conflict.md) | k3s's bundled Traefik claimed `hostPort: 80` through an nftables DNAT rule ahead of Istio |
