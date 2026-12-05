# Deployment Repo

GitOps-managed Kubernetes stack for stackcraft. Git is the source of truth;
**Flux CD** watches this repo and reconciles the cluster to match it.

## How it works

1. `flux bootstrap` installs Flux's controllers into the cluster and points
   them at this repo (a specific branch + path under `clusters/`).
2. Flux's own `flux-system` Kustomization watches `clusters/<env>/`, which
   contains a set of Flux `Kustomization` objects — one per component.
3. Each `Kustomization` object points at a folder under `deployments/`,
   applies it into a target namespace, and can declare `dependsOn` so
   components come up in the right order.
4. `postBuild.substitute` lets the same manifest set under `deployments/`
   be reused across environments with different values injected per cluster
   (e.g. Infisical identity/project IDs, environment name).

Flux `dependsOn` and health checks gate reconciliation; they do not sequence
the kubelet's restart of workloads that already exist when a node reboots.
Startup and readiness probes below keep services unready while they initialize,
and startup probes prevent liveness checks from restarting a slow cold start.
They do not limit CPU/memory or stagger pod starts, so resource sizing must be
based on observed node capacity and workload usage.

### Reconciliation dependencies (staging)

```text
namespaces -> shared infrastructure
infra-postgres + infra-redis + tailscale-operator -> apps-infisical
apps-infisical + infra-infisical-operator + infra-postgres
  + tailscale-operator -> apps-n8n
apps-infisical -> apps-vaultwarden
infra-postgres + infra-redis + tailscale-operator -> apps-immich
namespaces -> infra-caretta
apps-infisical + infra-infisical-operator -> infra-radar-credentials
infra-caretta + infra-prometheus + tailscale-operator
  + infra-radar-credentials -> infra-radar
infra-kyverno -> infra-kyverno-policies
```

Postgres, Redis, and the Tailscale operator come up first. Infisical depends
on all three (it needs the DB and needs Tailscale ingress for its own
hostname). Vaultwarden depends on Infisical, since it fetches its admin token
from Infisical at startup. Immich depends on Postgres, Redis, and Tailscale.
Radar's ServiceAccount and token-review permissions are applied before its
chart and proxy. Infisical synchronizes the password asynchronously; until it
does, the Tailscale Ingress already routes only to the unready auth proxy and
the chart's direct ingress is disabled. Radar also depends on Caretta for live
traffic metrics and the Tailscale operator for private browser access.
Caretta runs a privileged eBPF agent on each eligible node. cert-manager and
Kubescape are independent cluster infrastructure services. Kyverno policy
resources are reconciled separately after Kyverno; their Kustomization uses
`wait: false`.
Every HelmRelease in the shared deployment manifests retries failed upgrades
three times and rolls back to the last successful release, including after the
final failed attempt. This does not change initial-install failure handling.
Kubescape enables continuous configuration and image-vulnerability scans,
but leaves node and runtime scanning disabled by default. The Kyverno policies
are audit-only, so they report findings without blocking workloads.
Prometheus supplies seven days of local metric history and scrapes Caretta's
per-node eBPF endpoints every five seconds. Radar reads those metrics from the
existing Prometheus instance; Caretta's bundled VictoriaMetrics and Grafana
are disabled. Flow visibility is connection-level telemetry, not packet capture,
and traffic entering through Tailscale may be attributed to the in-cluster
Tailscale proxy rather than the original tailnet client.

## Folder layout

```text
.
├── .gitlab-ci.yml
├── .gitignore
├── .yamllint.yml
├── .trivyignore.yaml
├── Makefile
├── kind-config.yaml
├── README.md
├── clusters/
│   ├── staging/
│   │   ├── apps-*.yaml
│   │   ├── infra-*.yaml
│   │   ├── namespaces.yaml
│   │   ├── tailscale.yaml
│   │   └── flux-system/
│   │       ├── gotk-components.yaml
│   │       ├── gotk-sync.yaml
│   │       └── kustomization.yaml
│   └── production/
│       └── environment-specific reconciliation manifests
├── deployments/
│   ├── applications/ [namespace]
│   │   ├── infisical/
│   │   ├── immich/
│   │   ├── n8n/
│   │   └── vaultwarden/
│   ├── infrastructure/ [namespace]
│   │   ├── cert-manager/ — certificate lifecycle controller and CRDs
│   │   ├── caretta/ — eBPF service-traffic map and metrics backend
│   │   ├── kubescape/ — continuous Kubernetes configuration and image scanning
│   │   ├── kyverno/ — Kubernetes policy engine and audit-only policies
│   │   ├── prometheus/ — single Prometheus server, kube-state-metrics, and node-exporter
│   │   └── radar/ — Kubernetes dashboard and Caretta traffic map via Tailscale
│   └── tailscale/ [namespace]
│       ├── helmrelease.yaml
│       ├── helmrepository.yaml
│       └── kustomization.yaml
├── namespaces/
│   ├── applications.yaml
│   ├── caretta.yaml
│   ├── infrastructure.yaml
│   └── tailscale.yaml
└── scripts/
    └── validate-flux-deps.py
```

## Main services

### Infrastructure (`infrastructure` namespace)

- **Postgres** — shared database for apps that need one.
- **Redis** — shared cache.
- **Radar** — Kubernetes dashboard installed via a pinned Helm chart and
  exposed at the `radar` Tailscale hostname through a Basic Auth proxy
  (`admin` / `RADAR_PASSWD` from Infisical). Radar trusts the proxy's
  authenticated-user headers; the direct chart ingress is disabled, and a
  NetworkPolicy permits Radar traffic only from the proxy. The production
  Infisical project and `production` environment supply the password to both
  clusters. Production uses its existing Infisical identity; staging uses its
  existing Vaultwarden identity. Both identities must allow the `radar`
  ServiceAccount in the `infrastructure` namespace in their Kubernetes Auth
  configuration and have read access to the production project. The currently
  configured Token Reviewer JWT uses Radar's ServiceAccount, which is bound to
  Kubernetes' `system:auth-delegator` role so Infisical can validate its token.
  Anyone who can authenticate to
  Radar can see all cluster Secret data. It can read cluster Secrets, including
  Helm release records, and inspect RBAC, admission configuration, node runtime,
  logs, and metrics. It is not granted pod exec, port-forward, or Helm write
  permissions. Rotating `RADAR_PASSWD` in Infisical updates the Kubernetes
  Secret; restart the `radar-auth-proxy` Deployment to activate the new
  password.
- **Caretta** — privileged eBPF DaemonSet observing Kubernetes network
  connections across nodes. Prometheus scrapes its per-node metrics endpoints,
  and Radar reads the data from Prometheus. Caretta's bundled metrics stack is
  disabled. This provides a
  live service-connection map, not packet contents or guaranteed original
  tailnet-client attribution.
- **Prometheus** — one server per cluster, with persistent 4 GiB storage,
  seven-day retention, kube-state-metrics, and node-exporter. It also scrapes
  kubelet/cAdvisor metrics for pod CPU, memory, network, and filesystem charts.
  Grafana, Alertmanager, and Pushgateway are disabled.
- **cert-manager** — certificate lifecycle controller, installed via its
  official OCI Helm chart. Issuers and certificate policies are configured
  separately for each cluster. This installs the controller in Kubernetes;
  it does not add packages to the NixOS host.
- **Kubescape** — continuous Kubernetes configuration and image-vulnerability
  scanning, surfaced through Radar's cluster views. Persistent storage requires
  a default StorageClass and at least 5 GiB of available capacity. Node and
  runtime detections and vulnerability relevancy are disabled in the initial
  configuration. This avoids deploying the node agent, which is incompatible
  with the host's available K3s runtime path; configuration and image-
  vulnerability scanning remain enabled, but vulnerability results will not
  receive node-agent relevancy filtering. This installs the operator in
  Kubernetes, not on the NixOS host.
- **Kyverno** — Kubernetes policy engine; policies, reports, and violations
  are visible through Radar's cluster views. The audit-only policies in
  `deployments/infrastructure/kyverno/policies/` inspect application Pods for
  privileged containers, Pod-level non-root configuration, CPU/memory
  requests, mutable `latest` tags, missing health probes, and host access.
  They report findings without blocking deployments. Host access reports may
  include legitimate uses that should be reviewed before considering
  enforcement.
- **Tailscale operator** — provides the `tailscale` IngressClass used by
  every app/infra ingress in this repo instead of a public load balancer. It
  provisions TLS certificates for these Ingresses; do not set `tls[].secretName`
  unless the Ingress is intentionally using a Kubernetes TLS Secret.

### Applications (`applications` namespace)

- **Infisical** — self-hosted secrets manager. Ships with a `bootstrap.yaml`
  Job that idempotently creates its Postgres role/database on first run.
- **n8n** — workflow automation deployed through a Flux HelmRelease. Uses
  shared PostgreSQL and Redis, an n8n worker, persistent storage, Tailscale
  ingress, and Infisical-synchronized application secrets.
- **Vaultwarden** — self-hosted password manager (Bitwarden-compatible).
  Fetches its own admin token from Infisical at pod startup via a
  Kubernetes-auth login (no static secret ever stored in the cluster for
  this token) — see the Vaultwarden bootstrap script manifest.
- **Immich** — self-hosted photo and video management. Uses the shared
  PostgreSQL and Redis services, stores its media library on a persistent
  volume (5 GiB in staging, 60 GiB in production), and is exposed over
  Tailscale.

All applications are reachable only over Tailscale, never the public internet.

### Single-node recovery checks

- Postgres uses `pg_isready` for startup, readiness, and liveness. The startup
  probe allows up to 15 minutes for database recovery before Kubernetes treats
  startup as failed.
- Redis uses `redis-cli ping` for the same checks, allowing up to 15 minutes
  for append-only-file recovery.
- Infisical uses a TCP startup/readiness/liveness check on its HTTP port;
  Vaultwarden uses its `/alive` endpoint.
- Flux's health-check timeout for these components is 15 minutes so slow
  recovery does not immediately fail reconciliation.

These are health/readiness protections, not a boot-time CPU throttle or a
strict startup queue. Based on the supplied `kubectl top` snapshot and the
node's 16 CPU / approximately 15.2 GiB allocatable memory, baseline CPU and
memory requests are set on the measured Postgres, Redis, Infisical, Vaultwarden,
and Immich containers. These requests reserve scheduling capacity; they do not
cap actual consumption. Hard limits are intentionally not set from a single
snapshot because temporary memory peaks could trigger OOM kills. Review the
requests against Prometheus history after it has accumulated data, and size
chart-managed n8n and newly installed operators separately once their usage is
measured.

## Local production-network simulation

`kind-config.yaml` keeps the three-node production-shaped topology and reserves
the following addresses for an optional VIP simulation:

- `192.168.1.230` — kube-vip control-plane VIP
- `192.168.1.231-192.168.1.240` — MetalLB `LoadBalancer` Services

Install MetalLB and apply its pool with:

```sh
make setup-kind-lb
```

These addresses must be reachable on the Docker/Kind network. A normal Kind
Docker bridge does not advertise arbitrary `192.168.1.x` addresses onto the
physical LAN, so use a LAN-attached Docker network (or change the pool to an
unused subnet on the Docker bridge) before expecting clients outside Docker to
reach a `LoadBalancer` Service. The API continues to bootstrap through
`127.0.0.1:6443`; kube-vip can be layered on afterward when the Kind nodes share
the VIP-capable L2 network.

## Environments

- **staging** — the checked-in Flux source tracks the `staging` branch and
  reconciles `clusters/staging`.
- **production** — environment manifests exist under `clusters/production`,
  but the Flux bootstrap/controller manifests are not checked in there.
  Select its branch and bootstrap path explicitly when bootstrapping; do not
  assume it currently has the same checked-in source configuration as staging.

Per-environment values (Infisical identity ID, project ID, environment
name, etc.) are **not** hardcoded into `deployments/`. They're injected per
cluster via `postBuild.substitute` in each environment's
`clusters/<env>/apps-vaultwarden.yaml` / `apps-infisical.yaml`.

## Secrets

The manifests reference Kubernetes Secrets such as:

- `clustercreds-postgres`
- `clustercreds-infisical`

The deployment repo does not contain secret payloads. Initial cluster
credentials are provisioned out-of-band by the infrastructure repo or an
operator; application secrets are synchronized from Infisical where the
manifests configure that integration. Check the target cluster's secret
prerequisites before bootstrapping either environment.

## Makefile targets

Run `make help` for the full list. Highlights:

| Target | Description |
|:---|:---|
| `bootstrap-flux` | Bootstraps Flux against this repo (`GITLAB_TOKEN` required; override `FLUX_PATH`/`GIT_BRANCH` per environment) |
| `setup-prerequisites` | Adds Helm repos, installs the Reflector controller |
| `reconcile-<tier>` | Forces Flux to reconcile a specific Kustomization now, e.g. `make reconcile-apps-infisical` |
| `status-flux` | Shows all Kustomizations, HelmReleases, and sources |
| `status-radar` | Inspect Radar, its auth proxy, service, and Tailscale ingress |
| `status-caretta` | Inspect Caretta eBPF agents and its metrics service |
| `test` | Runs all local CI checks: yamllint, kubeconform (K8s + Flux CRD schemas), `kubectl kustomize` build validation, Flux `dependsOn` graph validation, Trivy scan |
| `clean` | Full teardown: uninstalls Flux, deletes managed namespaces, strips lingering finalizers |

## CI (GitLab)

Runs YAML lint, Kubernetes/Flux schema validation via kubeconform, Flux
Kustomize/dependency validation, Helm template validation for Radar and Caretta,
and a Trivy configuration scan (with accepted-risk exceptions documented
in `.trivyignore.yaml`). The Helm job currently skips external charts
without an explicit chart mapping; it does not template every HelmRelease
(including n8n). The pipeline also runs GitLab secret detection.

## Bottom line

- Git is the source of truth.
- Flux is the controller that watches it.
- Each environment uses an explicitly selected source ref and path.
  Staging currently tracks `staging`; production's source ref must be
  selected when it is bootstrapped.
- Dependency ordering (`dependsOn`) guarantees infra → Infisical →
  Vaultwarden, so secrets exist before the apps that need them start.
- Environment-specific values are injected at reconcile time via
  `postBuild.substitute`, not hardcoded into shared manifests.