# Node.js Prometheus Monitoring

A Node.js web application instrumented with Prometheus metrics, containerized with Docker, and deployed on Kubernetes (Minikube). The app exposes default and custom HTTP metrics scraped by the Prometheus Operator via a `ServiceMonitor`, with Grafana available for visualization.

---

## Architecture

```mermaid
flowchart LR
    Dev["👨‍💻 Developer"]
    DockerHub["🐳 Docker Hub"]

    Dev -->|docker build & push| DockerHub

    subgraph Minikube["☸️ Minikube Cluster"]

        subgraph AppNS["Namespace: default"]
            direction TB
            App["🟢 Node.js App\nport: 3000"]
            Svc["⚙️ ClusterIP Service\nport: 3000"]
            SM["🔍 ServiceMonitor\npath: /metrics"]
            App -->|exposes /metrics| Svc
            Svc -->|selected by| SM
        end

        subgraph MonNS["Namespace: monitoring  |  kube-prometheus-stack"]
            direction TB
            Prom["🔥 Prometheus\nport: 9090"]
            AM["🔔 Alertmanager"]
            Grafana["📊 Grafana\nport: 3000"]
            Prom -->|fires alerts| AM
            Prom -->|query metrics| Grafana
        end

        SM -->|scrape /metrics every 30s| Prom
        DockerHub -->|image pull| App
    end

    Browser["🖥️ Browser"]
    Browser -->|port-forward :3000| Svc
    Browser -->|port-forward :9090| Prom
    Browser -->|port-forward :3000| Grafana
```

---

## How Metric Scraping Works

Prometheus does not receive metrics — it **pulls** them. Here is the exact scraping flow:

1. The Node.js app uses the `prom-client` library to collect and expose metrics at the `GET /metrics` endpoint on port `3000`.
2. The `ServiceMonitor` resource (a Prometheus Operator CRD) is deployed in the `default` namespace. It selects the `nodeapp` Service using the label `app: nodeapp` and tells Prometheus to scrape the `/metrics` path on port `3000`.
3. The Prometheus Operator (running in the `monitoring` namespace) watches for `ServiceMonitor` resources across namespaces. It discovers the `monitoring-node-app` ServiceMonitor via the label `release: monitoring`.
4. Prometheus automatically adds the nodeapp as a scrape target and polls `GET http://nodeapp:3000/metrics` at a regular interval (default: every 30 seconds).
5. The scraped metric data is stored in Prometheus's time-series database and made available for querying via PromQL and Grafana dashboards.

```
nodeapp Pod (/metrics)
        ↓  exposes
nodeapp Service (port 3000)
        ↓  selected by
ServiceMonitor (monitoring-node-app)
        ↓  discovered by
Prometheus Operator
        ↓  configures
Prometheus Server → scrapes GET /metrics every 30s
        ↓  stores time-series data
Grafana → visualizes metrics
```

---

## Application Endpoints

The Express server exposes the following routes:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the main HTML page. Increments request counter and records a simulated random response duration (500ms – 10,000ms) |
| `GET` | `/metrics` | Exposes all collected Prometheus metrics in text format for scraping |
| `GET` | `/profile-picture-andrea` | Serves a JPEG profile image |
| `GET` | `/profile-picture-ari` | Serves a JPEG profile image |

---

## Metrics In Detail

### 1. HTTP Request Count — `http_request_operations_total`

- **Type:** Counter
- **Description:** Tracks the total cumulative number of HTTP requests made to the `/` endpoint. The counter increments by 1 on every request and never resets (unless the app restarts).
- **How it works in code:**
  ```js
  const httpRequestsTotal = new client.Counter({
    name: 'http_request_operations_total',
    help: 'Total number of Http requests'
  })
  // Incremented on every GET / request
  httpRequestsTotal.inc();
  ```
- **PromQL queries:**
  ```promql
  # Total requests received so far
  http_request_operations_total

  # Request rate per second over the last 5 minutes
  rate(http_request_operations_total[5m])
  ```

---

### 2. HTTP Request Duration — `http_request_duration_seconds`

- **Type:** Histogram
- **Description:** Measures how long each request to `/` takes to complete, in seconds. The app deliberately simulates a **random response delay between 500ms and 10,000ms** to generate realistic latency data across different histogram buckets.
- **Buckets:** `[0.1, 0.5, 2, 5, 10]` seconds — each bucket counts how many requests completed within that time threshold.
- **How it works in code:**
  ```js
  const httpRequestDurationSeconds = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of Http requests in seconds',
    buckets: [0.1, 0.5, 2, 5, 10]
  })

  var simulateTime = Math.floor(Math.random() * (10000 - 500 + 1) + 500)

  setTimeout(function() {
    var end = new Date() - start
    httpRequestDurationSeconds.observe(end / 1000); // record in seconds
  }, simulateTime)
  ```
- **What gets stored per scrape:**
  ```
  http_request_duration_seconds_bucket{le="0.1"}   # requests completing in < 0.1s
  http_request_duration_seconds_bucket{le="0.5"}   # requests completing in < 0.5s
  http_request_duration_seconds_bucket{le="2"}     # requests completing in < 2s
  http_request_duration_seconds_bucket{le="5"}     # requests completing in < 5s
  http_request_duration_seconds_bucket{le="10"}    # requests completing in < 10s
  http_request_duration_seconds_bucket{le="+Inf"}  # all requests
  http_request_duration_seconds_sum               # total time spent across all requests
  http_request_duration_seconds_count             # total number of observed requests
  ```
- **PromQL queries:**
  ```promql
  # 95th percentile request duration over the last 5 minutes
  histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

  # Average request duration
  rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])

  # Percentage of requests slower than 2 seconds
  1 - (rate(http_request_duration_seconds_bucket{le="2"}[5m]) / rate(http_request_duration_seconds_count[5m]))
  ```

---

### 3. Default Node.js Metrics

Collected automatically every 5 seconds via `collectDefaultMetrics({ timeout: 5000 })`:

| Metric | Description |
|---|---|
| `process_cpu_seconds_total` | Total CPU time used by the Node.js process |
| `process_resident_memory_bytes` | RAM currently used by the process |
| `nodejs_heap_size_used_bytes` | V8 heap memory in use |
| `nodejs_event_loop_lag_seconds` | Event loop delay (indicates app responsiveness) |
| `nodejs_gc_duration_seconds` | Time spent in garbage collection |
| `nodejs_active_handles_total` | Number of active libuv handles (sockets, timers, etc.) |

---

## Application Screenshots

### 1. Node.js Application UI — `http://localhost:3000`

![App UI](screenshots/app-ui.png)

The web application serves a simple team page titled **"List of projects team is working on"**, displaying two team members with profile photos, roles, and assigned projects:

| Name | Role | Projects |
|---|---|---|
| Andrea Hill | DevOps Engineer | AWS Migration, Backup Automation |
| Ari Baker | Software Developer | Online Shop, ERP Software |

Every visit to this page:
- Increments `http_request_operations_total` by 1
- Triggers a random simulated delay (500ms – 10,000ms) that is recorded into `http_request_duration_seconds`

---

### 2. Raw Prometheus Metrics — `http://localhost:3000/metrics`

![Metrics Endpoint](screenshots/metrics-endpoint.png)

This is the raw Prometheus text output scraped by Prometheus. From this snapshot (after **92 requests**):

```
# Total HTTP requests received
http_request_operations_total 92

# Request duration histogram buckets
http_request_duration_seconds_bucket{le="0.1"}   0    ← 0 requests completed in < 0.1s
http_request_duration_seconds_bucket{le="0.5"}   0    ← 0 requests completed in < 0.5s
http_request_duration_seconds_bucket{le="2"}    11    ← 11 requests completed in < 2s
http_request_duration_seconds_bucket{le="5"}    30    ← 30 requests completed in < 5s
http_request_duration_seconds_bucket{le="10"}   92    ← all 92 requests completed in < 10s
http_request_duration_seconds_bucket{le="+Inf"} 92

http_request_duration_seconds_sum   568.38       ← total time spent across all requests
http_request_duration_seconds_count 92
```

**Key observations from the data:**
- **Average request duration:** `568.38s ÷ 92 requests ≈ 6.17 seconds` per request — confirming the simulated random delay is working as designed (500ms–10s range)
- **0 fast requests:** No requests completed under 0.5 seconds, which reflects the minimum simulated delay of 500ms
- **All requests slow:** 100% of requests fell in the 2–10 second range, spread across the upper histogram buckets
- The `nodejs_gc_duration_seconds` and `nodejs_heap_space_size_used_bytes` metrics are also visible — these are collected automatically every 5 seconds by `collectDefaultMetrics`

---

### 3. Grafana Dashboard — Nodeapp Telemetry

![Grafana Dashboard](screenshots/grafana-dashboard.png)

The **Nodeapp Telemetry** dashboard in Grafana shows two panels visualizing live metrics over the last 15 minutes:

**Left Panel — HTTP Request Rate**
- Shows the per-second rate of incoming requests (`rate(http_request_operations_total[5m])`)
- Values oscillate between **0 and 0.5 requests/second**, reflecting the manual page loads during testing
- Peaks correspond to bursts of requests; flat sections at 0 indicate idle periods

**Right Panel — HTTP Request Duration**
- Shows the average request duration in seconds (`rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])`)
- Values range between **0 and 3 seconds** on average over 5-minute windows
- Spikes align with the simulated random delays (up to 10s per request), averaged out over the scrape window
- The metric source label confirms scraping from: `container="nodeapp"`, `endpoint="service"`, `instance="10.244.0.26:3000"`, `namespace="default"`

---

## Project Structure

```
Nodejs-App-Monitoring/
├── app/
│   ├── server.js          # Express app with Prometheus instrumentation
│   ├── index.html         # Frontend HTML page
│   └── images/            # Profile images served by the app
├── Dockerfile             # Docker build config (node:18-alpine)
├── k8s-config.yaml        # Kubernetes Deployment, Service, ServiceMonitor
├── package.json           # Node.js dependencies (express, prom-client)
└── README.md
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/)
- Docker Hub account

---

## Setup & Deployment

### 1. Start Minikube

```bash
minikube start
kubectl cluster-info
```

### 2. Build and Push Docker Image

```bash
docker build -t ndubuisip/demo-app:nodeapp .
docker push ndubuisip/demo-app:nodeapp
```

> The Dockerfile uses `node:18-alpine` as the base image. Earlier attempts with `node:13-alpine` failed with `Cannot find module 'node:events'` because Node 13 does not support the `node:` protocol prefix used by newer versions of Express. Node 18 resolves this.

### 3. Install Prometheus Stack via Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```

This installs the full `kube-prometheus-stack` which includes:
- **Prometheus Operator** — manages Prometheus instances and watches for `ServiceMonitor` CRDs
- **Prometheus Server** — scrapes and stores metrics
- **Grafana** — visualization dashboards
- **Alertmanager** — alerting rules and notifications
- **kube-state-metrics** — Kubernetes cluster-level metrics

Verify installation:

```bash
helm ls -A
kubectl --namespace monitoring get pods -l "release=monitoring"
```

### 4. Deploy the Node.js App

```bash
kubectl apply -f k8s-config.yaml
```

This creates three Kubernetes resources:

| Resource | Kind | Purpose |
|---|---|---|
| `nodeapp` | Deployment | Runs the nodeapp container, pulls `ndubuisip/demo-app:nodeapp` |
| `nodeapp` | Service (ClusterIP) | Exposes the pod internally on port 3000 |
| `monitoring-node-app` | ServiceMonitor | Instructs Prometheus to scrape `/metrics` on port 3000 |

Verify:

```bash
kubectl get pods
kubectl get svc
```

### 5. Access the Application

```bash
kubectl port-forward svc/nodeapp 3000:3000
```

Open: [http://localhost:3000](http://localhost:3000)

Each page load on `/` will:
- Increment `http_request_operations_total` by 1
- Record a random duration (500ms–10s) into `http_request_duration_seconds`

### 6. Access Prometheus UI

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
```

Open: [http://localhost:9090](http://localhost:9090)

Useful queries to run:

```promql
# Total number of requests received by the app
http_request_operations_total

# Request rate per second (last 5 minutes)
rate(http_request_operations_total[5m])

# 95th percentile request duration
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Average request duration
rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])
```

### 7. Access Grafana

```bash
# Get admin password
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode; echo

# Port-forward Grafana pod
export POD_NAME=$(kubectl get pod -n monitoring \
  -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=monitoring" \
  -o name)
kubectl port-forward $POD_NAME 3000 -n monitoring
```

Open: [http://localhost:3000](http://localhost:3000) — login with username `admin` and the decoded password.

---

## Run Locally (without Kubernetes)

```bash
npm install
node app/server.js
```

App runs on [http://localhost:3000](http://localhost:3000)

Visit `http://localhost:3000/metrics` to see raw Prometheus metrics output.

---

## Teardown

```bash
kubectl delete -f k8s-config.yaml
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
minikube stop
```
