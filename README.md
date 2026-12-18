# Online Food Ordering System - SET B

**Student:** Divyanshi Gautam  
**Roll Number:** 202401100400087  
**Section:** B

## 1. Project Overview

An Online Food Ordering System deployed using Docker and Kubernetes, with Prometheus and Grafana for performance monitoring, visualization, and alerting.

## 2. Technology Stack

- Frontend: Angular and Nginx
- Backend: Java, Spring Boot, Maven
- Database: MySQL
- Containerization: Docker
- Orchestration: Kubernetes with Minikube
- Monitoring: Prometheus and Grafana

## 3. Project Components

- Frontend and backend Dockerfiles
- Kubernetes Namespace: `food-ordering`
- ConfigMap and Secret
- MySQL Deployment, Service, and PersistentVolumeClaim
- Backend and frontend Deployments and Services
- Frontend NodePort exposure
- Prometheus configuration and deployment
- Grafana dashboard and alert configuration

## 4. Deployment Instructions

### Step 1: Start Minikube

```bash
minikube start
```

### Step 2: Deploy Kubernetes Resources

Run from the project root directory:

```bash
kubectl apply -f k8s/
```

### Step 3: Verify Deployment

```bash
kubectl get pods,svc,pvc -n food-ordering
```

Check that the application Pods are Running and Ready and that the MySQL PVC is Bound.

### Step 4: Access the Frontend

```bash
minikube service frontend -n food-ordering --url
```

Open the URL returned by Minikube in your browser.

## 5. Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/api/menu` | Retrieve food menu |
| `/api/orders` | Submit demo orders |
| `/health` | Backend health check |
| `/actuator/prometheus` | Application metrics |

## 6. Monitoring Setup

**Prometheus Targets:** http://localhost:9091/targets

**Grafana:** http://localhost:3001

Note: These local URLs require the corresponding port-forwarding sessions to be active.

### PromQL Queries

**1. HTTP Request Rate**

```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**2. 95th Percentile HTTP Response Latency**

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**3. HTTP 5xx Response Rate**

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

## 7. Grafana Dashboard and Alerting

**Dashboard:** Food Ordering Application Performance

Dashboard panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, where available.

**Alert Rule:** High HTTP p95 Latency (>1s for 2m)

The alert includes a minimum-traffic condition to avoid false alerts when there are no requests.

## 8. Verification Checklist

- Frontend, backend, MySQL, and Prometheus Pods are Running.
- MySQL PVC is Bound.
- Frontend application loads successfully.
- Menu API and demo order API work.
- Backend metrics endpoint is accessible.
- Prometheus backend target is UP.
- Grafana dashboard displays monitoring panels.
- HTTP latency alert rule is configured.

## 9. GitHub Submission

**Repository:**  
https://github.com/Divyanshi2601/SSED-ESE-Set-B

**Pull Request:**  
https://github.com/atindeRR/SSED-ESE-Set-B/pull/19

The Pull Request is open and awaiting teacher review and merge.

---

**Project:** SET B - Online Food Ordering System  
**Course:** SSED (AI316B)
