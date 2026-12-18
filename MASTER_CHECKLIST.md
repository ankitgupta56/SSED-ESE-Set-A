# SSED ESE Set-A Master Checklist

Student: Ankit Kumar Gupta  
Branch: B.Tech  
Set: A  
Roll number: 202401100300048

| Practical | Requirement | Maximum Marks | Implementation Status | Verification Status | Evidence Location | Remaining Issue |
|---|---|---:|---|---|---|---|
| Q1 | Frontend and backend Dockerfiles/builds | 6 | Complete | Passed locally | `frontend/Dockerfile`, `backend/Dockerfile`, `artifacts/execution/live-verification.txt` | None |
| Q1 | Image tagging and registry push | 4 | Complete | Public tags verified | `docker-compose.yml`, Kubernetes evidence | None |
| Q1 | Namespace, Deployments and Services | 10 | Complete | All Pods Ready | `k8s/`, Kubernetes evidence | None |
| Q1 | ConfigMap and Secret | 4 | Complete | Keys verified, values redacted | `k8s/01-configmap.yaml`, runtime Secret evidence | None |
| Q1 | PostgreSQL PVC and persistence | 4 | Complete | Bound; survived two Pod replacements | `k8s/03-database-pvc.yaml`, Kubernetes evidence | None |
| Q1 | Ingress/NodePort and connectivity | 4 | Complete | Port-forward fallback passed | `k8s/07-ingress.yaml`, `artifacts/evidence/16-k8s-book-catalogue.png` | Kind has no Ingress controller |
| Q1 | Resource limits and health probes | 4 | Complete | Verified live | `k8s/05-backend.yaml`, `k8s/06-frontend.yaml` | None |
| Q1 | Demonstration and deployment evidence | 4 | Complete | Catalogue/order/persistence passed | `artifacts/evidence/16-k8s-book-catalogue.png`, Kubernetes evidence | None |
| Q1 | Documentation and submission quality | 4 | Complete | Reviewed | `README.md`, this checklist | PR awaits confirmation |
| Q2 | Metrics endpoint and instrumentation | 6 | Complete | Passed locally | `backend/src/server.js`, `artifacts/execution/live-verification.txt` | None |
| Q2 | Prometheus scrape and target | 6 | Complete | Target UP | `prometheus/prometheus.yml`, `artifacts/execution/live-verification.txt` | None |
| Q2 | PromQL queries and interpretation | 8 | Complete | All three return Kubernetes data | `README.md`, `EXECUTION_REPORT.md`, Kubernetes evidence | None |
| Q2 | Grafana datasource/dashboard panels | 15 | Complete | Four populated panels verified | `grafana/`, `artifacts/evidence/19-k8s-grafana-dashboard.png` | None |
| Q2 | Alert rule and demonstration | 10 | Complete | Kubernetes Prometheus firing; Grafana active | `k8s/10-grafana.yaml`, `artifacts/evidence/18-k8s-alert-firing.png` | None |
| Q2 | Documentation and evidence | 5 | Complete | Genuine evidence captured | `README.md`, `SCREENSHOT_CHECKLIST.md`, `artifacts/` | None |
| | **Total** | **100** | | | | |

This is a project audit checklist, not an official score. The repository contains no official verifier or grading script.
