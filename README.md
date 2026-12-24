

\# Go SRE Reliability Platform



A cloud-native reliability engineering project built with Go, Kubernetes, Docker, Prometheus, Grafana, and Istio.



\## Project Overview



This project demonstrates how to build, deploy, monitor, and test Go microservices in a local Kubernetes environment.



It focuses on practical Site Reliability Engineering (SRE) concepts, including service health monitoring, metrics collection, containerisation, Kubernetes orchestration, and service-to-service security.



\## Architecture



```mermaid

flowchart TD

&#x20;   A\[Client] --> B\[Istio Service Mesh]

&#x20;   B --> C\[API Service]

&#x20;   B --> D\[Orders Service]

&#x20;   C --> E\[Prometheus]

&#x20;   D --> E

&#x20;   E --> F\[Grafana Dashboard]

&#x20;   G\[GitHub Actions] --> H\[Automated Tests and Builds]

```



\## Technology Stack



\- \*\*Language:\*\* Go

\- \*\*Containers:\*\* Docker

\- \*\*Orchestration:\*\* Kubernetes (Kind)

\- \*\*Monitoring:\*\* Prometheus

\- \*\*Visualisation:\*\* Grafana

\- \*\*Service Mesh:\*\* Istio

\- \*\*Security:\*\* Strict mTLS policy

\- \*\*CI:\*\* GitHub Actions

\- \*\*Local Environment:\*\* Windows 11 and Docker Desktop



\## Microservices



\### API Service



\- HTTP server on port 8081

\- Health endpoint: `/health`

\- Readiness endpoint: `/ready`

\- Prometheus metrics: `/metrics`

\- Request counters and latency histograms



\### Orders Service



\- HTTP server on port 8082

\- Health endpoint: `/health`

\- Readiness endpoint: `/ready`

\- Orders endpoint: `/orders`

\- Prometheus metrics: `/metrics`

\- Request counters and latency histograms



\## Kubernetes



Both services are deployed in the `go-sre` namespace.



\- Two replicas per service

\- Kubernetes ClusterIP services

\- Liveness and readiness probes

\- CPU and memory requests and limits

\- Istio sidecar injection

\- Strict mTLS policy



\## Monitoring



Prometheus collects metrics from both Go services.



Grafana provides a dashboard for:

\- API request counts

\- Orders request counts

\- API request latency



\## Automated Testing



Go unit tests cover:

\- API health endpoint

\- API readiness endpoint

\- API root endpoint

\- Orders health endpoint

\- Orders readiness endpoint

\- Orders endpoint



Run tests locally:



```powershell

go test ./...

```



Build both services:



```powershell

go build ./services/api

go build ./services/orders

```



\## CI Pipeline



GitHub Actions runs automatically on pushes and pull requests targeting `main`.



The workflow:

1\. Checks out the repository.

2\. Sets up Go.

3\. Downloads dependencies.

4\. Runs automated tests.

5\. Builds both services.



\## Running Locally



Start the API:



```powershell

go run ./services/api

```



Start Orders in another PowerShell window:



```powershell

go run ./services/orders

```



Check the endpoints:



\- http://localhost:8081/health

\- http://localhost:8081/metrics

\- http://localhost:8082/health

\- http://localhost:8082/orders

\- http://localhost:8082/metrics



\## Project Scope



This project is developed and tested locally using Kind and Docker Desktop. It does not require paid cloud infrastructure.



\## Future Improvements



\- Service-level objectives (SLOs)

\- Prometheus alerting rules

\- Reliability and failure-injection tests

\- Incident response runbooks

\- Authentication and authorisation



