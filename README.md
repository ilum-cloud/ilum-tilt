# Ilum Local Development with Tilt

Ilum is a modular data lakehouse platform that runs on Kubernetes. This repository provides a [Tilt](https://tilt.dev) configuration that deploys the [ilum/ilum](https://artifacthub.io/packages/helm/ilum/ilum) Helm chart from the official repository into a local cluster. The core platform — including the UI, API, MinIO object storage, MongoDB, PostgreSQL, Marquez lineage, Hive Metastore, and Gitea — starts automatically, while 22 optional modules (notebooks, orchestration, analytics, monitoring, and data-catalog tools) can be enabled on demand.

Tilt provides a live web dashboard at `localhost:10350` with per-service log streaming, automatic port forwarding, resource dependency ordering, and file watching that triggers redeployment when you edit `values-dev.yaml`. The Tilt UI groups resources into labeled categories (infra, core, notebooks, orchestration, analytics, monitoring, data-catalog) for easy navigation.

A bundled metrics-server is included for `kubectl top` support, and an optional `.env` file can inject a license key without editing the Tiltfile.

## Prerequisites

Make sure the following tools are installed and available on your `PATH` before proceeding.

| Tool | Minimum version | Purpose |
|------|-----------------|---------|
| [Tilt](https://docs.tilt.dev/install.html) | v0.33+ | Orchestrates the local development loop |
| [Helm](https://helm.sh/docs/intro/install/) | v3+ | Renders and installs Kubernetes charts |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | — | Communicates with the cluster |
| [Docker](https://docs.docker.com/get-docker/) | — | Container runtime for Kind and k3d |
| [Kind](https://kind.sigs.k8s.io/), [k3d](https://k3d.io/), or [Minikube](https://minikube.sigs.k8s.io/) | — | Local Kubernetes cluster provider |

## Quickstart

The fastest way to get started is with Kind. Five steps and you are up and running.

**1. Create a Kind cluster**

```bash
$ kind create cluster --name ilum-dev
```

**2. Configure environment (optional)**

Copy the example environment file and set your license key if you have one:

```bash
$ cp .env.example .env
$ edit .env   # set LICENSE_KEY=your-key
```

**3. Start the core platform**

```bash
$ tilt up
```

This deploys the Ilum Helm chart (ilum/ilum v6.7.1 from `https://charts.ilum.cloud`) with all core services. Tilt opens a browser dashboard where you can monitor resource status and logs.

**4. Enable optional modules**

Pass the modules you need with repeated `--modules` flags:

```bash
$ tilt up -- --modules=airflow --modules=superset
```

> **Note:** Each module requires its own `--modules` flag. The syntax is `--modules=airflow --modules=superset`, not comma-separated.

**5. Open the Ilum Dashboard**

Once the resources are ready, visit [http://localhost:9777](http://localhost:9777) in your browser.

To tear everything down, press `Ctrl+C` in the terminal running Tilt, then delete the cluster:

```bash
$ kind delete cluster --name ilum-dev
```

## Configuration Parameters

All Tilt settings are passed after a `--` separator on the `tilt up` command line.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `modules` | string_list | _(none)_ | Optional modules to enable. Use one flag per module. |
| `ns-mode` | string | `simple` | Namespace layout. `simple` uses the `ilum-dev` namespace; `production` uses the `ilum` namespace to match production naming conventions. |
| `cluster` | string | `kind` | Local cluster provider. Determines which kubeconfig context Tilt connects to. |

Each cluster value maps to a specific context:

| Cluster value | Kubernetes context |
|---------------|--------------------|
| `kind` | `kind-ilum-dev` |
| `k3d` | `k3d-ilum-dev` |
| `minikube` | `minikube` |

To use k3d instead of Kind, for example:

```bash
$ k3d cluster create ilum-dev
$ tilt up -- --cluster=k3d
```

## Module Catalog

The 22 optional modules are grouped into five categories. Enable any combination by repeating the `--modules` flag.

| Module | Category | Description |
|--------|----------|-------------|
| `kafka` | infra | Distributed event streaming platform |
| `openldap` | infra | Lightweight LDAP directory server |
| `ilum-jupyter` | notebooks | Single-user Jupyter with Sparkmagic |
| `ilum-jupyterhub` | notebooks | Multi-user JupyterHub (k8s 1.28+) |
| `ilum-zeppelin` | notebooks | Apache Zeppelin notebooks |
| `mageai` | notebooks | Mage.ai data pipeline tool |
| `streamlit` | notebooks | Streamlit application server |
| `airflow` | orchestration | Apache Airflow workflow orchestration |
| `superset` | orchestration | Apache Superset data exploration |
| `n8n` | orchestration | Workflow automation platform |
| `kestra` | orchestration | Event-driven orchestration engine |
| `nifi` | orchestration | Apache NiFi dataflow management |
| `mlflow` | analytics | ML experiment tracking and model registry |
| `trino` | analytics | Distributed SQL query engine |
| `clickhouse` | analytics | Column-oriented analytics database |
| `langfuse` | analytics | LLM observability and analytics |
| `nessie` | data-catalog | Git-like catalog for data lakes |
| `ilum-unity-catalog` | data-catalog | Unity Catalog metadata service |
| `kube-prometheus-stack` | monitoring | Prometheus, Grafana, and Alertmanager |
| `loki` | monitoring | Log aggregation system |
| `promtail` | monitoring | Log shipping agent for Loki |
| `graphite-exporter` | monitoring | Graphite-to-Prometheus metrics bridge |

> **Note:** Some modules have additional infrastructure requirements. For instance, `mageai` needs PostgreSQL and Redis, and `langfuse` requires a custom Docker image built with the correct base path. Refer to the GUIDE.md for details.

## Port Forward Reference

Tilt automatically forwards local ports so you can access services from your browser or CLI tools without `kubectl port-forward`.

### Always-on ports

These are available whenever the core platform is running.

| Local port | Container port | Service |
|------------|----------------|---------|
| 9777 | 9777 | Ilum UI Dashboard |
| 9888 | 9888 | Ilum Core API |
| 33333 | 33333 | Ilum Core gRPC |
| 8080 | 8080 | Ilum REST API |
| 9001 | 9001 | MinIO Console |
| 8998 | 8998 | Livy Proxy |
| 3000 | 3000 | Marquez UI |
| 3001 | 3000 | Gitea |

### Conditional ports

These are forwarded only when the corresponding module is enabled.

| Local port | Container port | Service | Module required |
|------------|----------------|---------|-----------------|
| 8888 | 8888 | Jupyter | `ilum-jupyter` |
| 8082 | 8080 | Airflow | `airflow` |
| 8088 | 8088 | Superset | `superset` |
| 5000 | 5000 | MLflow | `mlflow` |
| 3002 | 3000 | Grafana | `kube-prometheus-stack` |

> **Note:** Some services remap their container port to a different local port to avoid collisions. For example, Airflow listens on 8080 inside the cluster but is forwarded to local port 8082, since the Ilum REST API already occupies 8080.

## Links

| Resource | URL |
|----------|-----|
| Development Guide | [GUIDE.md](GUIDE.md) |
| Ilum Documentation | [https://ilum.cloud/docs](https://ilum.cloud/docs) |
| Tilt Documentation | [https://docs.tilt.dev](https://docs.tilt.dev) |
| Ilum Helm Chart on ArtifactHub | [https://artifacthub.io/packages/helm/ilum/ilum](https://artifacthub.io/packages/helm/ilum/ilum) |
