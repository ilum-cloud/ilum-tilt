# Ilum Tilt Guide

This guide covers local development of the Ilum data lakehouse platform using [Tilt](https://tilt.dev/). Tilt orchestrates the entire ilum stack on a local Kubernetes cluster, giving you a single command to deploy, a live-updating web UI, and automatic redeployment when you change configuration. Whether you are onboarding for the first time or rebuilding a custom stack for a specific workflow, this guide walks you through every step.

## Table of Contents

- [Ilum Tilt Guide](#ilum-tilt-guide)
  - [Table of Contents](#table-of-contents)
  - [1. Overview](#1-overview)
  - [2. Prerequisites](#2-prerequisites)
    - [Tools](#tools)
    - [System Requirements](#system-requirements)
    - [OS Notes](#os-notes)
    - [Install Commands](#install-commands)
  - [3. Cluster Setup](#3-cluster-setup)
    - [3.1 Kind (Recommended)](#31-kind-recommended)
    - [3.2 k3d](#32-k3d)
    - [3.3 Minikube](#33-minikube)
    - [3.4 Windows / WSL2 Configuration](#34-windows--wsl2-configuration)
  - [4. Getting Started](#4-getting-started)
  - [5. Configuration Deep Dive](#5-configuration-deep-dive)
    - [5.1 Cluster Type](#51-cluster-type)
    - [5.2 Namespace Mode](#52-namespace-mode)
    - [5.3 Module Selection](#53-module-selection)
  - [6. Module Catalog](#6-module-catalog)
    - [6.1 Core Platform (Always On)](#61-core-platform-always-on)
    - [6.2 Notebooks](#62-notebooks)
    - [6.3 Orchestration](#63-orchestration)
    - [6.4 Analytics](#64-analytics)
    - [6.5 Monitoring](#65-monitoring)
    - [6.6 Data Catalog](#66-data-catalog)
    - [6.7 Infrastructure](#67-infrastructure)
  - [7. Port Forwarding Reference](#7-port-forwarding-reference)
    - [Always-On Port Forwards](#always-on-port-forwards)
    - [Conditional Port Forwards](#conditional-port-forwards)
  - [8. Customizing values-dev.yaml](#8-customizing-values-devyaml)
    - [Current Defaults](#current-defaults)
    - [Adding Your Own Overrides](#adding-your-own-overrides)
    - [Important](#important)
  - [9. Common Recipes](#9-common-recipes)
    - [Minimal (Core Only)](#minimal-core-only)
    - [Data Science Stack](#data-science-stack)
    - [Data Engineering Stack](#data-engineering-stack)
    - [Full Monitoring Stack](#full-monitoring-stack)
    - [Analytics Platform](#analytics-platform)
    - [Everything](#everything)
  - [10. Upgrading](#10-upgrading)
    - [Chart Version](#chart-version)
    - [Adding or Removing Modules](#adding-or-removing-modules)
    - [Updating values-dev.yaml](#updating-values-devyaml)
    - [Forcing a Clean Redeploy](#forcing-a-clean-redeploy)
  - [11. Troubleshooting](#11-troubleshooting)
    - ["no such file or directory: values-dev.yaml"](#no-such-file-or-directory-values-devyaml)
    - ["failed to parse values-dev.yaml"](#failed-to-parse-values-devyaml)
    - ["nodePort 31777 already allocated"](#nodeport-31777-already-allocated)
    - ["might be production"](#might-be-production)
    - ["Unknown module: X"](#unknown-module-x)
    - ["unknown flag: --bogus"](#unknown-flag---bogus)
    - [Pods Stuck in Init or ContainerCreating](#pods-stuck-in-init-or-containercreating)
    - [MongoDB Connection Errors](#mongodb-connection-errors)
    - [Helm Timeout](#helm-timeout)
  - [12. FAQ](#12-faq)

---

## 1. Overview

Tilt is a local development orchestrator that watches your configuration files, deploys resources into a Kubernetes cluster, and provides a live web dashboard at `localhost:10350`. The Ilum Tiltfile uses Tilt's `helm_remote` extension to deploy the **ilum/ilum** All-In-One (AIO) Helm chart -- the same umbrella chart used in production -- into a local cluster. Each service gets its own resource in the Tilt UI, grouped into labeled categories (infra, core, notebooks, orchestration, analytics, monitoring, data-catalog) with dependency ordering and individual port forwarding.

The deployment flow looks like this:

1. **Tilt** reads the `Tiltfile`, your `values-dev.yaml` overrides, and `.env` (if present).
2. Tilt deploys a **metrics-server** (for `kubectl top` support).
3. Tilt downloads and renders the ilum Helm chart from `https://charts.ilum.cloud` via `helm_remote`.
4. Kubernetes pulls images, creates pods, and starts services.
5. Tilt sets up port forwards so you can reach every service on `localhost`.
6. Each service appears as an individual resource in the Tilt UI, grouped by category (infra, core, notebooks, etc.).

The result is a fully functional ilum stack -- Spark backend, web UI, object storage, metadata store, lineage tracking, and any optional modules you select -- running on your laptop with a single `tilt up` command.

---

## 2. Prerequisites

### Tools

You need the following tools installed before using the Tiltfile:

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| `tilt` | >= 0.33 | Local dev orchestrator |
| `helm` | >= 3.0 | Kubernetes package manager |
| `kubectl` | any recent | Kubernetes CLI |
| `docker` | any recent | Container runtime |
| One of: `kind`, `k3d`, `minikube` | -- | Local Kubernetes cluster |

### System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPUs | 4 | 6+ |
| RAM | 8 GB | 16 GB (if enabling multiple optional modules) |
| Disk | 20 GB free | 40 GB free |

### OS Notes

**Linux:** All tools install natively. Docker must be running as a daemon (`sudo systemctl start docker`). Add your user to the `docker` group to avoid `sudo`:

```
$ sudo usermod -aG docker $USER && newgrp docker
```

**macOS:** Use Homebrew for most tools. Docker Desktop provides both the Docker daemon and a built-in Kubernetes option, but for the Tiltfile you should use Kind, k3d, or minikube as your cluster.

**Windows:** Run everything inside WSL2 with a Linux distribution (Ubuntu recommended). Install Docker Desktop with the WSL2 backend enabled. All commands in this guide assume a Linux-style shell.

### Install Commands

```bash
# Tilt
$ curl -fsSL https://raw.githubusercontent.com/tilt-dev/tilt/master/scripts/install.sh | bash

# Helm
$ curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# kubectl
$ curl -fsSLo /tmp/kubectl \
    "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
$ chmod +x /tmp/kubectl && sudo mv /tmp/kubectl /usr/local/bin/kubectl
```

Cluster-specific install commands are covered in the next section.

---

## 3. Cluster Setup

The Tiltfile supports three local Kubernetes providers. You only need one. Each provider creates a cluster whose context name is hard-coded in the Tiltfile's safety check (`allow_k8s_contexts`), so you must use the exact cluster names shown below.

| Provider | Cluster Name | Context Name |
|----------|-------------|--------------|
| Kind | `ilum-dev` | `kind-ilum-dev` |
| k3d | `ilum-dev` | `k3d-ilum-dev` |
| minikube | (default) | `minikube` |

### 3.1 Kind (Recommended)

[Kind](https://kind.sigs.k8s.io/) (Kubernetes-in-Docker) runs a full Kubernetes cluster inside Docker containers. It is lightweight, fast to create, and the recommended option for local ilum development.

**Install Kind:**

```
$ curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
$ chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
$ kind --version
kind version 0.32.0
```

On macOS, use Homebrew instead:

```
$ brew install kind
```

**Create the cluster:**

```
$ kind create cluster --name ilum-dev
Creating cluster "ilum-dev" ...
 ✓ Ensuring node image (kindest/node:v1.31.0)
 ✓ Preparing nodes
 ✓ Writing configuration
 ✓ Starting control-plane
 ✓ Installing CNI
 ✓ Installing StorageClass
Set kubectl context to "kind-ilum-dev"
```

**Verify the context:**

```
$ kubectl cluster-info --context kind-ilum-dev
Kubernetes control plane is running at https://127.0.0.1:36789
```

> **Note:** Kind clusters persist across Docker restarts. To delete the cluster later, run `kind delete cluster --name ilum-dev`.

**Resource tuning:** By default, Kind uses whatever resources Docker makes available. If you are running Docker Desktop, increase its memory allocation to at least 8 GB (16 GB recommended) in the Docker Desktop settings under Resources.

### 3.2 k3d

[k3d](https://k3d.io/) wraps k3s (a lightweight Kubernetes distribution) in Docker containers. It starts faster than Kind and uses fewer resources, but has some differences in networking behavior.

**Install k3d:**

```
$ curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
$ k3d version
k3d version v5.7.1
```

On macOS:

```
$ brew install k3d
```

**Create the cluster:**

```
$ k3d cluster create ilum-dev
INFO[0000] Creating cluster "ilum-dev"
INFO[0015] Cluster "ilum-dev" created successfully
```

**Verify the context:**

```
$ kubectl cluster-info --context k3d-ilum-dev
Kubernetes control plane is running at https://0.0.0.0:43567
```

> **Note:** k3d bundles Traefik as its default ingress controller. This does not conflict with the ilum Tiltfile, which uses port forwards rather than ingress resources.

**Delete the cluster:**

```
$ k3d cluster delete ilum-dev
```

### 3.3 Minikube

[Minikube](https://minikube.sigs.k8s.io/) is the most established local Kubernetes tool. It supports multiple drivers (Docker, VirtualBox, HyperKit, etc.) and provides built-in add-ons for dashboards, metrics, and ingress.

**Install minikube:**

```
$ curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
$ sudo install minikube-linux-amd64 /usr/local/bin/minikube
$ minikube version
minikube version: v1.34.0
```

On macOS:

```
$ brew install minikube
```

**Start the cluster:**

```
$ minikube start --cpus=4 --memory=8192 --driver=docker
* minikube v1.34.0 on Ubuntu 24.04
* Using the docker driver based on user configuration
* Starting "minikube" primary control-plane node
* Done! kubectl is now configured to use "minikube"
```

> **Note:** Unlike Kind and k3d, minikube does not include the cluster name in its context. The context is simply `minikube`, and the Tiltfile expects exactly that. Do not rename the minikube context.

**Delete the cluster:**

```
$ minikube delete
```

### 3.4 Windows / WSL2 Configuration

If you are running Docker Desktop on Windows with WSL2, you need to allocate sufficient resources. Create or edit `~/.wslconfig`:

```
[wsl2]
memory=18192MB
processors=12
swap=18192MB

[experimental]
autoMemoryReclaim=disabled
```

After editing, restart WSL:

```
$ wsl --shutdown
```

Then reopen your terminal and start Docker Desktop. This gives WSL2 enough memory to run the full ilum stack with optional modules.

---

## 4. Getting Started

With your cluster running, you are ready to launch ilum. Open a terminal in the repository root (where the `Tiltfile` and `values-dev.yaml` files live).

**Configure environment (optional):**

If you have an ilum license key, copy the example environment file and set it:

```
$ cp .env.example .env
$ edit .env   # set LICENSE_KEY=your-key
```

The `.env` file is loaded automatically by the Tiltfile. If no `.env` file exists, Tilt continues silently with no warning.

**Start Tilt:**

```
$ tilt up -- --cluster=kind
Tilt started on http://localhost:10350/
```

Tilt runs in the foreground. It will:

1. Add the ilum Helm chart repository (`helm repo add ilum-charts https://charts.ilum.cloud`).
2. Create the `ilum-dev` namespace.
3. Run `helm upgrade --install ilum ilum-charts/ilum` with the chart version (v6.7.1), your `values-dev.yaml` overrides, and module enable/disable flags.
4. Set up port forwards for all core services.

**Open the Tilt UI:** Navigate to [http://localhost:10350](http://localhost:10350) in your browser. The UI shows every Kubernetes resource managed by the release, along with build status, logs, and port forward links.

**Wait for pods to become ready.** The first deployment pulls several container images and can take 5-10 minutes depending on your internet speed. Monitor progress in the Tilt UI or with kubectl:

```
$ kubectl get pods -n ilum-dev --watch
NAME                          READY   STATUS    RESTARTS   AGE
ilum-core-6f8b9c7d4-x2k9m    1/1     Running   0          3m
ilum-ui-5d4c8b7a2-j7n3p      1/1     Running   0          3m
ilum-api-7a2b3c4d5-k8m1n     1/1     Running   0          3m
...
```

**Access the ilum UI:** Once the `ilum-ui` pod is running, open [http://localhost:9777](http://localhost:9777) in your browser. Log in with the default credentials:

- **Username:** `admin`
- **Password:** `admin`

You should see the ilum dashboard with Spark cluster management, job submission, and the module sidebar.

**Stopping Tilt:**

Press `Ctrl+C` in the terminal where Tilt is running, or run:

```
$ tilt down
```

This removes the Helm release and all Kubernetes resources from the namespace. Persistent volume claims (PVCs) may remain; delete them manually if you want a fully clean slate:

```
$ kubectl delete pvc --all -n ilum-dev
```

---

## 5. Configuration Deep Dive

The Tiltfile accepts three configuration parameters, all passed after the `--` separator in the `tilt up` command.

### 5.1 Cluster Type

The `--cluster` flag tells Tilt which Kubernetes context to allow. This is a safety mechanism: Tilt refuses to deploy to any context not explicitly listed, protecting you from accidentally deploying to a production cluster.

| Flag Value | Expected Context | Cluster Provider |
|-----------|-----------------|-----------------|
| `kind` (default) | `kind-ilum-dev` | Kind |
| `k3d` | `k3d-ilum-dev` | k3d |
| `minikube` | `minikube` | minikube |

If you pass an unknown cluster type, Tilt exits immediately with an error:

```
Unknown cluster type: docker-desktop. Must be one of: kind, k3d, minikube
```

If your current kubectl context does not match the expected context for the chosen cluster type, Tilt exits with a safety error indicating the context "might be production." Switch to the correct context before running `tilt up`:

```
$ kubectl config use-context kind-ilum-dev
$ tilt up -- --cluster=kind
```

### 5.2 Namespace Mode

The `--ns-mode` flag controls which Kubernetes namespace ilum deploys into.

| Flag Value | Namespace Created | Use Case |
|-----------|------------------|----------|
| `simple` (default) | `ilum-dev` | Day-to-day development, safe isolation |
| `production` | `ilum` | Testing production-like namespace naming |

The namespace is created automatically by the Tiltfile using the `namespace_create` extension.

> **Note:** If you previously ran a deployment in one namespace mode and switch to the other without running `tilt down` first, you may encounter a `nodePort 31777 already allocated` error. The ilum-ui service uses NodePort 31777, and only one NodePort allocation can exist per port across all namespaces. Always `tilt down` the previous deployment before switching namespace modes.

### 5.3 Module Selection

The `--modules` flag enables optional modules on top of the always-on core platform. Each module you want to enable requires its own `--modules` flag -- the flags are **not** comma-separated.

**Correct syntax (repeated flags):**

```
$ tilt up -- --cluster=kind --modules=airflow --modules=superset
```

**Incorrect syntax (comma-separated -- this does not work):**

```
$ tilt up -- --cluster=kind --modules=airflow,superset
```

If you specify a module name that does not exist, Tilt exits with an error and prints the full list of available modules:

```
Unknown module: spark-thrift. Available modules: airflow, clickhouse,
graphite-exporter, ilum-jupyter, ilum-jupyterhub, ilum-unity-catalog,
ilum-zeppelin, kafka, kestra, kube-prometheus-stack, langfuse, loki,
mageai, mlflow, n8n, nessie, nifi, openldap, promtail, streamlit,
superset, trino
```

Any module not explicitly enabled via `--modules` is explicitly disabled (its Helm condition is set to `false`). This means you get a clean, deterministic deployment every time.

**Multi-flag modules:** Some modules set additional Helm flags beyond their condition key. For example, enabling `kafka` also sets `ilum-core.communication.type=kafka` so ilum-core uses Kafka for inter-service communication instead of gRPC. Enabling `trino` also sets `ilum-sql.config.trino.enabled=true`. These companion flags are applied automatically -- you don't need to set them manually.

**Metastore conflict:** The `nessie` and `ilum-unity-catalog` modules are alternative metastore backends that replace the default Hive Metastore. Enabling either one automatically disables Hive Metastore and configures ilum-core accordingly. You cannot enable both `nessie` and `ilum-unity-catalog` at the same time:

```
$ tilt up -- --modules=nessie --modules=ilum-unity-catalog
Conflicting metastore modules: nessie, ilum-unity-catalog.
Only one alternative metastore can be active at a time.
```

---

## 6. Module Catalog

The ilum platform consists of 11 always-on core modules and 22 optional modules organized into six categories.

### 6.1 Core Platform (Always On)

These modules are deployed on every `tilt up` invocation. They cannot be disabled individually.

| Module | Purpose | Forwarded Port |
|--------|---------|---------------|
| ilum-core | Backend API (Spring Boot on Spark), gRPC and HTTP | localhost:9888 |
| ilum-ui | Web frontend (React + Nginx reverse proxy) | localhost:9777 |
| ilum-api | REST API gateway | localhost:8080 |
| ilum-sql (kyuubi) | SQL engine for Spark | -- |
| ilum-hive-metastore | Hive Metastore for table metadata | -- |
| ilum-livy-proxy | Apache Livy session proxy | localhost:8998 |
| ilum-marquez | Data lineage tracking (Marquez) | localhost:3000 |
| gitea | Git server for notebook and job versioning | localhost:3001 |
| mongodb | Metadata store | -- |
| postgresql | Relational database backend | -- |
| minio | S3-compatible object storage | localhost:9001 |

These eleven modules form the minimum viable ilum deployment. Together they provide Spark job management, a web interface, SQL access, object storage, metadata persistence, lineage tracking, and a Git server.

### 6.2 Notebooks

Interactive notebook environments for data exploration and pipeline development.

| Module | Description |
|--------|-------------|
| `ilum-jupyter` | Single-user Jupyter with Sparkmagic integration. Connects directly to ilum-core for Spark sessions. Port forwarded to localhost:8888 when enabled. |
| `ilum-jupyterhub` | Multi-user JupyterHub deployment with Kubernetes spawner. Requires Kubernetes >= 1.28. Best suited for team environments where each user needs an isolated notebook server. |
| `ilum-zeppelin` | Apache Zeppelin notebook server. Provides a different notebook experience with built-in visualization and Spark interpreter support. |
| `mageai` | Mage.ai data pipeline tool. Offers a visual interface for building ETL/ELT pipelines. Requires PostgreSQL and Redis (provided by the AIO chart). |
| `streamlit` | Streamlit application server for building interactive data apps and dashboards with Python. |

### 6.3 Orchestration

Workflow scheduling, automation, and data exploration tools.

| Module | Description |
|--------|-------------|
| `airflow` | Apache Airflow for workflow orchestration. Define DAGs in Python to schedule Spark jobs, data pipelines, and multi-step workflows. Port forwarded to localhost:8082 when enabled. |
| `superset` | Apache Superset for data exploration and dashboards. Connect to Trino, ClickHouse, or any JDBC source to build interactive visualizations. Port forwarded to localhost:8088 when enabled. |
| `n8n` | n8n workflow automation platform. Low-code tool for connecting APIs, databases, and services into automated workflows. |
| `kestra` | Kestra event-driven orchestration engine. Declarative YAML-based workflow definitions with a rich plugin ecosystem. |
| `nifi` | Apache NiFi for data flow management. Visual drag-and-drop interface for routing, transforming, and delivering data between systems. |

### 6.4 Analytics

Query engines, ML experiment tracking, and observability tools.

| Module | Description |
|--------|-------------|
| `mlflow` | MLflow experiment tracking and model registry. Log parameters, metrics, and artifacts from Spark ML or any Python ML framework. Port forwarded to localhost:5000 when enabled. |
| `trino` | Trino distributed SQL query engine. Federated queries across data sources (MinIO, PostgreSQL, Hive, Iceberg) with ANSI SQL. |
| `clickhouse` | ClickHouse column-oriented analytics database. High-performance OLAP queries on large datasets. |
| `langfuse` | Langfuse LLM observability platform. Trace, evaluate, and debug LLM application calls. Requires a custom Docker image built with `NEXT_PUBLIC_BASE_PATH=/external/langfuse`. |

### 6.5 Monitoring

Metrics collection, log aggregation, and alerting.

| Module | Description |
|--------|-------------|
| `kube-prometheus-stack` | Prometheus + Grafana monitoring stack. Collects cluster and application metrics, provides pre-built dashboards, and supports alerting rules. Grafana is port forwarded to localhost:3002 when enabled. |
| `loki` | Grafana Loki log aggregation system. Indexes and queries logs from all pods without requiring a full-text search index. Works best alongside kube-prometheus-stack for the Grafana UI. |
| `promtail` | Promtail log shipping agent. Runs as a DaemonSet on every node, tailing container logs and shipping them to Loki. Enable alongside `loki` for a complete logging pipeline. |
| `graphite-exporter` | Graphite metrics exporter. Translates Graphite protocol metrics into Prometheus format for ingestion by kube-prometheus-stack. |

### 6.6 Data Catalog

Metadata management and catalog services for data governance.

| Module | Description |
|--------|-------------|
| `nessie` | Nessie Git-like data catalog. Provides Git-style branching and versioning for Iceberg tables, enabling experimentation without affecting production data. |
| `ilum-unity-catalog` | Unity Catalog implementation. Centralized metadata and access management for tables, volumes, and ML models across the lakehouse. |

### 6.7 Infrastructure

Supporting infrastructure services.

| Module | Description |
|--------|-------------|
| `kafka` | Apache Kafka event streaming platform. Provides a distributed message bus for event-driven architectures, change data capture, and streaming ingestion into the lakehouse. |
| `openldap` | OpenLDAP directory service. Centralized user directory for authentication and authorization across ilum modules. |

---

## 7. Port Forwarding Reference

Tilt automatically sets up port forwards so you can access services on `localhost` without needing `kubectl port-forward`. The following table lists every port forward configured in the Tiltfile.

### Always-On Port Forwards

| Local Port | Container Port | Service | URL |
|-----------|---------------|---------|-----|
| 9777 | 9777 | ilum-ui | http://localhost:9777 |
| 9888 | 9888 | ilum-core | http://localhost:9888 |
| 33333 | 33333 | ilum-core gRPC | grpc://localhost:33333 |
| 8080 | 8080 | ilum-api | http://localhost:8080 |
| 9001 | 9001 | MinIO Console | http://localhost:9001 |
| 8998 | 8998 | Livy Proxy | http://localhost:8998 |
| 3000 | 3000 | Marquez UI | http://localhost:3000 |
| 3001 | 3000 | Gitea | http://localhost:3001 |

### Conditional Port Forwards

These are only active when the corresponding module is enabled.

| Local Port | Container Port | Service | Required Module |
|-----------|---------------|---------|----------------|
| 8888 | 8888 | Jupyter | `ilum-jupyter` |
| 8082 | 8080 | Airflow | `airflow` |
| 8088 | 8088 | Superset | `superset` |
| 5000 | 5000 | MLflow | `mlflow` |
| 3002 | 3000 | Grafana | `kube-prometheus-stack` |

> **Note:** If you already have a service running on any of these ports (for example, a local Node.js app on 3000 or a Python app on 5000), the port forward will fail silently or show a bind error in the Tilt UI. Stop the conflicting service before running `tilt up`, or modify the port forwards in the Tiltfile.

---

## 8. Customizing values-dev.yaml

The `values-dev.yaml` file is your local override file for the ilum AIO Helm chart. The Tiltfile passes it to Helm via `--values=./values-dev.yaml`, and Tilt watches the file for changes -- any edit triggers an automatic redeployment.

### Current Defaults

Out of the box, `values-dev.yaml` contains two overrides:

```yaml
# Standalone MongoDB (skip replica set overhead for local dev)
mongodb:
  architecture: "standalone"

# Override MongoDB URI to match standalone mode
ilum-core:
  mongo:
    uri: "mongodb://ilum-mongodb:27017/ilum-default"
```

The first override switches MongoDB from its default replica set mode (which requires multiple pods and a StatefulSet) to standalone mode, which is faster and uses fewer resources. The second override changes the MongoDB connection string from the replica set URI (`mongodb://ilum-mongodb-0.ilum-mongodb-headless:27017,...?replicaSet=rs0`) to a simple standalone URI. Both are required -- without the URI override, ilum-core will fail to connect to MongoDB with `MongoNetworkError: getaddrinfo ENOTFOUND` errors.

### Adding Your Own Overrides

You can add any value supported by the ilum AIO chart. Common examples:

**Change replica counts:**

```yaml
ilum-core:
  replicaCount: 2
```

**Override default passwords:**

```yaml
mongodb:
  architecture: "standalone"
  auth:
    rootPassword: "my-dev-password"

minio:
  auth:
    rootPassword: "my-minio-password"
```

**Disable persistence (ephemeral volumes for faster teardown):**

```yaml
mongodb:
  architecture: "standalone"
  persistence:
    enabled: false

minio:
  persistence:
    enabled: false
```

**Set resource limits:**

```yaml
ilum-core:
  resources:
    limits:
      memory: "4Gi"
    requests:
      memory: "2Gi"
```

> **Note:** The Tiltfile calls `watch_file('values-dev.yaml')`, so any time you save this file, Tilt automatically runs `helm upgrade` with the new values. You do not need to restart Tilt.

### Important

The `values-dev.yaml` file must exist in the repository root. If it is missing, Tilt will fail with:

```
Error: no such file or directory: values-dev.yaml
```

If the file exists but contains invalid YAML, you will see:

```
Error: failed to parse values-dev.yaml
```

---

## 9. Common Recipes

Below are concrete `tilt up` invocations for common development scenarios. All examples assume a Kind cluster; replace `--cluster=kind` with `--cluster=k3d` or `--cluster=minikube` as needed.

### Minimal (Core Only)

The simplest deployment with just the core platform. Good for backend development or testing chart changes.

```
$ tilt up -- --cluster=kind
```

This deploys the 11 core modules with no optional services. Requires approximately 4 GB of RAM.

### Data Science Stack

Jupyter for interactive exploration and MLflow for experiment tracking.

```
$ tilt up -- --cluster=kind --modules=ilum-jupyter --modules=mlflow
```

After deployment, open Jupyter at http://localhost:8888 and MLflow at http://localhost:5000. Jupyter comes pre-configured with Sparkmagic for Spark connectivity.

### Data Engineering Stack

Workflow orchestration with Airflow, federated SQL with Trino, and event-driven pipelines with Kestra.

```
$ tilt up -- --cluster=kind --modules=airflow --modules=trino --modules=kestra
```

Airflow is accessible at http://localhost:8082. Use Airflow DAGs to submit Spark jobs to ilum-core and query results via Trino.

### Full Monitoring Stack

Prometheus, Grafana, Loki, and Promtail for complete metrics and log observability.

```
$ tilt up -- --cluster=kind --modules=kube-prometheus-stack --modules=loki --modules=promtail
```

Grafana is accessible at http://localhost:3002. The stack provides pre-built dashboards for Kubernetes metrics and a Loki data source for querying pod logs.

### Analytics Platform

Superset dashboards on top of Trino and ClickHouse.

```
$ tilt up -- --cluster=kind --modules=superset --modules=trino --modules=clickhouse
```

Superset is accessible at http://localhost:8088. Connect Superset to Trino for federated queries across your data lakehouse.

### Everything

All 22 optional modules enabled. This requires significant resources.

```
$ tilt up -- --cluster=kind \
    --modules=kafka \
    --modules=ilum-jupyter \
    --modules=ilum-jupyterhub \
    --modules=ilum-zeppelin \
    --modules=airflow \
    --modules=superset \
    --modules=mlflow \
    --modules=trino \
    --modules=kube-prometheus-stack \
    --modules=loki \
    --modules=promtail \
    --modules=n8n \
    --modules=kestra \
    --modules=nifi \
    --modules=nessie \
    --modules=ilum-unity-catalog \
    --modules=mageai \
    --modules=streamlit \
    --modules=clickhouse \
    --modules=langfuse \
    --modules=openldap \
    --modules=graphite-exporter
```

> **Note:** The full deployment with all modules requires at least 16 GB of RAM allocated to your Docker/cluster environment. On machines with less memory, pods will be evicted or stuck in `Pending` state. Start with a smaller recipe and add modules as needed.

---

## 10. Upgrading

### Chart Version

The ilum chart version is set in the `ILUM_VERSION` variable at the top of the Tiltfile. To upgrade to a newer release:

1. Open the `Tiltfile` and update the version:

```python
ILUM_VERSION = '6.8.0'  # was 6.7.1
```

2. Run `tilt up` again. Tilt detects the version change and runs `helm upgrade` with the new chart.

Helm handles the rolling upgrade automatically. Existing data in persistent volumes is preserved across upgrades.

### Adding or Removing Modules

You do not need to modify any files to change the module set. Simply re-run `tilt up` with a different set of `--modules` flags:

```
$ tilt up -- --cluster=kind --modules=airflow
```

If you previously had `superset` enabled and omit it from the new command, Tilt will run `helm upgrade` with `superset.enabled=false`, and Helm will remove the Superset pods and services.

### Updating values-dev.yaml

Because the Tiltfile watches `values-dev.yaml`, any edit to this file triggers an automatic `helm upgrade`. You can change values while Tilt is running -- no restart needed. The Tilt UI shows the upgrade progress in real time.

### Forcing a Clean Redeploy

If an upgrade leaves resources in a broken state, tear everything down and start fresh:

```
$ tilt down
$ kubectl delete pvc --all -n ilum-dev
$ tilt up -- --cluster=kind
```

---

## 11. Troubleshooting

### "no such file or directory: values-dev.yaml"

**Cause:** The `values-dev.yaml` file is missing from the repository root.

**Fix:** Create the file. At minimum it needs the MongoDB standalone and URI overrides:

```
$ cat values-dev.yaml
mongodb:
  architecture: "standalone"
ilum-core:
  mongo:
    uri: "mongodb://ilum-mongodb:27017/ilum-default"
```

If you cloned the repo fresh, this file should already exist. Check that you are running `tilt up` from the correct directory.

### "failed to parse values-dev.yaml"

**Cause:** The YAML syntax in `values-dev.yaml` is invalid (wrong indentation, tabs instead of spaces, missing colons).

**Fix:** Validate your YAML:

```
$ helm template ilum-charts/ilum --values=./values-dev.yaml
```

Helm's error output will point to the exact line with the syntax problem.

### "nodePort 31777 already allocated"

**Cause:** Another Helm release is already using NodePort 31777. This happens when you run `tilt up` in one namespace mode, then switch to another without running `tilt down` first, or if you have a separate manual Helm installation of ilum.

**Fix:** Tear down the existing release first:

```
$ tilt down
$ tilt up -- --cluster=kind --ns-mode=production
```

If the error persists, check for orphaned services:

```
$ kubectl get svc --all-namespaces | grep 31777
```

### "might be production"

**Cause:** Your current kubectl context does not match the expected local development context. Tilt's `allow_k8s_contexts` safety check blocks deployment to unrecognized contexts, protecting you from accidentally deploying to a production cluster.

**Fix:** Switch to the correct context for your cluster type:

```
$ kubectl config use-context kind-ilum-dev   # for Kind
$ kubectl config use-context k3d-ilum-dev    # for k3d
$ kubectl config use-context minikube        # for minikube
```

### "Unknown module: X"

**Cause:** You passed a `--modules` value that does not match any entry in the module registry.

**Fix:** The error message prints the full list of available module names. Check for typos. Common mistakes include using `jupyter` instead of `ilum-jupyter`, or `prometheus` instead of `kube-prometheus-stack`.

### "unknown flag: --bogus"

**Cause:** A typo in your Tilt config flags. The Tiltfile only defines three parameters: `--modules`, `--ns-mode`, and `--cluster`.

**Fix:** Check your command against the supported flags:

```
$ tilt up -- --cluster=kind --ns-mode=simple --modules=airflow
```

### Pods Stuck in Init or ContainerCreating

**Cause:** Container images are still being pulled. The first deployment downloads several GB of images.

**Fix:** Wait. Monitor progress in the Tilt UI or with:

```
$ kubectl get pods -n ilum-dev
$ kubectl describe pod <pod-name> -n ilum-dev
```

Look at the Events section of the pod description. If you see `ImagePullBackOff`, check your internet connection and Docker Hub rate limits.

### MongoDB Connection Errors

**Cause:** If `values-dev.yaml` is empty or missing the MongoDB overrides, two things can go wrong: (1) MongoDB starts in replica set mode requiring multiple pods and StatefulSet DNS, and (2) ilum-core tries to connect using the replica set URI (`mongodb://ilum-mongodb-0.ilum-mongodb-headless:27017,...?replicaSet=rs0`) which doesn't exist in standalone mode. The symptom is `MongoNetworkError: getaddrinfo ENOTFOUND ilum-mongodb-0.ilum-mongodb-headless` in the ilum-core init container logs.

**Fix:** Ensure `values-dev.yaml` contains both the architecture and URI overrides:

```yaml
mongodb:
  architecture: "standalone"
ilum-core:
  mongo:
    uri: "mongodb://ilum-mongodb:27017/ilum-default"
```

### Helm Timeout

**Cause:** The Helm install or upgrade exceeded the 10-minute timeout. This usually means the cluster does not have enough CPU or memory to schedule all pods.

**Fix:** Check cluster resource usage:

```
$ kubectl top nodes
$ kubectl get pods -n ilum-dev | grep -v Running
```

Reduce the number of enabled modules, or increase the resources available to your cluster (more CPUs and memory in Docker Desktop settings, or `minikube start --cpus=6 --memory=12288`).

---

## 12. FAQ

**Can I use Docker Compose instead of Tilt?**

No. The ilum platform is packaged as a Helm chart designed for Kubernetes. Tilt provides Helm integration, a live web UI for monitoring resources, automatic redeployment on file changes, and port forward management. Docker Compose cannot replicate this workflow.

**How do I access Grafana?**

Enable the `kube-prometheus-stack` module and open http://localhost:3002. Grafana is port forwarded from container port 3000 to local port 3002 (to avoid conflict with the Marquez UI on port 3000).

**Can I run multiple ilum releases simultaneously?**

No. The ilum-ui service uses NodePort 31777, and Kubernetes only allows one NodePort allocation per port per cluster. Running two releases will cause the second to fail with a port conflict. Use `tilt down` before starting a different configuration.

**How do I connect to the ilum API?**

The ilum-core API is available at http://localhost:9888 (gRPC and HTTP). The ilum REST API (ilum-api) is available at http://localhost:8080. Use the REST API for programmatic access to jobs, sessions, and cluster management.

**Where can I find logs?**

There are three ways to view logs:

1. **Tilt UI** at http://localhost:10350 -- click on any resource to see its logs in real time.
2. **kubectl** -- run `kubectl logs <pod-name> -n ilum-dev` for any pod.
3. **Loki + Grafana** -- enable the `loki`, `promtail`, and `kube-prometheus-stack` modules for centralized log aggregation with a search interface in Grafana at http://localhost:3002.
