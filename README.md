# DevOps Application - AWS CI/CD Pipeline

![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![Flask](https://img.shields.io/badge/Flask-REST_API-000000)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939)
![Trivy](https://img.shields.io/badge/Trivy-DevSecOps-1904DA)
![AWS](https://img.shields.io/badge/AWS-ECR%20%26%20EKS-FF9900)

## Overview

A containerized Python Flask application developed as part of an end-to-end Cloud-Native CI/CD Platform on AWS using DevSecOps and GitOps practices.

The project automates application testing, vulnerability scanning, Docker image creation, Amazon ECR image publication and Kubernetes deployment through Argo CD.

## Project Repositories

| Repository | Purpose |
|---|---|
| [devops-infra](https://github.com/berlinjaish/devops-infra) | AWS infrastructure and complete project documentation |
| [devops-app](https://github.com/berlinjaish/devops-app) | Application source code and Jenkins pipeline |
| [devops-gitops](https://github.com/berlinjaish/devops-gitops) | Kubernetes manifests and GitOps deployment |

## Architecture

![Project Architecture](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/docs/aws-cicd-architecture.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Application runtime |
| Flask | REST API framework |
| Gunicorn | WSGI application server |
| Pytest | Automated unit testing |
| Docker | Application containerization |
| Jenkins | Continuous integration |
| Trivy | Vulnerability scanning |
| Amazon ECR | Private container registry |
| Amazon EKS | Kubernetes orchestration |
| Argo CD | GitOps continuous deployment |
| Prometheus | Application metrics |
| Grafana | Monitoring dashboards |

## Application Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| / | GET | Application message and version |
| /health | GET | Application health status |
| /metrics | GET | Prometheus-compatible metrics |

### Application Response

Example response from version 2.0.0:

```json
{
&#x20; "message": "Hello from the AWS CI/CD pipeline - Version 2",
&#x20; "version": "2.0.0"
}
```

### Health Response

```json
{
&#x20; "status": "ok"
}
```

## Project Structure

```text
devops-app/
├── app.py
├── test_app.py
├── requirements.in
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── VERSION
├── .gitignore
└── README.md
```

| File | Responsibility |
|---|---|
| app.py | Flask application and metrics endpoints |
| test_app.py | Automated application unit tests |
| requirements.in | Direct application dependencies |
| requirements.txt | Pinned Python dependencies |
| Dockerfile | Container image configuration |
| Jenkinsfile | Automated CI and DevSecOps pipeline |
| VERSION | Application release version |
| .gitignore | Local file exclusions |

## Local Development

### Prerequisites

- Python 3.12
- Git
- Docker
- pip

### Clone Repository

```bash
git clone https://github.com/berlinjaish/devops-app.git
cd devops-app
```

### Install Dependencies

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
pip install pytest
```

The activation command above is for Windows Git Bash.

### Run Application

```bash
python app.py
```

Application endpoints:

- http://localhost:5000/
- http://localhost:5000/health
- http://localhost:5000/metrics

## Automated Unit Testing

```bash
pytest -v
```

| Test | Result |
|---|---|
| Application endpoint | PASS |
| Health endpoint | PASS |
| Total tests | 2 Passed |

## Docker Containerization

### Build Image

```bash
docker build -t devops-app:local .
```

### Run Container

```bash
docker run -d --name devops-app -p 5000:5000 devops-app:local
```

### Validate Application

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
curl http://localhost:5000/metrics
```

### Remove Container

```bash
docker rm -f devops-app
```

### Container Configuration

| Configuration | Value |
|---|---|
| Base Image | python:3.12-slim |
| Working Directory | /app |
| Container Port | 5000 |
| Runtime User | appuser |
| Application Server | Gunicorn |
| Workers | 1 |
| Threads | 4 |

The application container is configured to run as a non-root user.

## CI/CD Pipeline

Jenkins manages automated application testing, security scanning, container image creation and GitOps configuration updates.

### Pipeline Workflow

```text
Developer
&#x20;   |
&#x20;   v
GitHub Application Repository
&#x20;   |
&#x20;   v
Jenkins SCM Polling
&#x20;   |
&#x20;   v
Checkout and Initialization
&#x20;   |
&#x20;   v
Automated Unit Tests
&#x20;   |
&#x20;   v
Trivy Filesystem Scan
&#x20;   |
&#x20;   v
Docker Image Build
&#x20;   |
&#x20;   v
Trivy Container Image Scan
&#x20;   |
&#x20;   v
Amazon ECR Image Publication
&#x20;   |
&#x20;   v
GitOps Repository Update
&#x20;   |
&#x20;   v
Argo CD Synchronization
&#x20;   |
&#x20;   v
Amazon EKS Deployment
```

### Pipeline Stages

| Stage | Responsibility |
|---|---|
| Checkout | Retrieve application source code |
| Init | Generate image tag and read application version |
| Unit Tests | Execute Pytest tests |
| Filesystem Scan | Detect dependency vulnerabilities |
| Docker Build | Build application container image |
| Image Scan | Detect container vulnerabilities |
| Push to ECR | Publish approved container image |
| Update GitOps | Update deployment image and version |
| Post Actions | Logout and clean temporary resources |

### Pipeline Automation

- GitHub SCM polling.
- Automated builds after application changes.
- Concurrent builds disabled.
- Build history limited to 10 builds.
- Jenkins-managed GitHub credentials.
- Automated image tagging.
- Automated GitOps repository updates.

## DevSecOps Security Gates

### Filesystem Scan

```bash
trivy fs --no-progress --severity HIGH,CRITICAL --exit-code 1 .
```

The pipeline fails when matching HIGH or CRITICAL vulnerabilities are detected.

### Container Image Scan

```bash
trivy image --no-progress --severity CRITICAL --ignore-unfixed --exit-code 1 devops-app:local
```

The container image security gate blocks images containing fixable CRITICAL vulnerabilities.

### Security Practices

- Non-root application container.
- Pinned Python dependencies.
- Automated vulnerability scanning.
- Enforced security thresholds.
- Immutable ECR image tags.
- ECR scan on push.
- IAM role-based AWS authentication.
- Jenkins-managed GitHub credentials.
- Automated pipeline cleanup.

### Negative Security Gate Test

An isolated Jenkins test job was created to validate security gate enforcement using an intentionally vulnerable dependency.

| Validation | Result |
|---|---|
| Test Dependency | Django 2.2.0 |
| HIGH Vulnerabilities | 16 |
| CRITICAL Vulnerabilities | 6 |
| Total Findings | 22 |
| Trivy Exit Code | 1 |
| Simulated Deployment Stage | Skipped |
| Jenkins Test Build | FAILURE |
| Security Gate Validation | PASS |

The vulnerable dependency was used only in an isolated test job and was not deployed to Amazon EKS.

## Container Image Versioning

Container images are tagged using the Jenkins build number and Git commit hash.

### Published Image Tags

| Build | Image Tag |
|---|---|
| 1 | 1-9e1dd78 |
| 2 | 2-440cb1b |
| 3 | 3-a4a892b |
| 4 | 4-6f1e54b |
| 5 | 5-6f1e54b |

The VERSION file is used by Jenkins to update the application version in the GitOps deployment manifest.

This provides traceability between application source code, Jenkins builds and deployed container images.

## GitOps Deployment

After successful security scanning:

1. Jenkins pushes the approved image to Amazon ECR.
2. Jenkins updates the image tag and application version in the GitOps repository.
3. Argo CD detects the configuration changes.
4. Argo CD synchronizes Kubernetes manifests.
5. EKS worker nodes pull the required image.
6. Kubernetes performs the application rollout.
7. Health probes validate the application.

Jenkins does not directly deploy the application to Kubernetes. Argo CD manages continuous deployment using Git as the source of truth.

## Application Monitoring

The application exposes Prometheus-compatible metrics through the /metrics endpoint.

The app_requests_total counter records requests to the root application endpoint.

Prometheus collects application metrics, and Grafana provides visualization.

### Grafana Monitoring Panels

| Panel | Purpose |
|---|---|
| Total Application Requests | Current scraped request counter sum |
| Application Request Rate | Requests per second |
| Healthy Application Pods | Successfully scraped application targets |
| Application CPU Usage | CPU consumption per pod |
| Application Memory Usage | Memory consumption per pod |

## Application Upgrade and Rollback

The application was upgraded from version 1.0.0 to version 2.0.0 through the automated CI/CD pipeline.

A GitOps rollback was subsequently performed to restore version 1.0.0.

| Configuration | Before Rollback | After Rollback |
|---|---|---|
| Application Version | 2.0.0 | 1.0.0 |
| Image Tag | 5-6f1e54b | 3-a4a892b |
| Application Health | Healthy | Healthy |

Argo CD automatically synchronized the reverted GitOps configuration without rebuilding the previous container image.

## Testing and Validation

| Validation | Result |
|---|---|
| Local Docker Build | PASS |
| Automated Unit Tests | 2 Passed |
| Jenkins Application Builds | 5 Successful |
| Trivy Filesystem Scan | PASS |
| Trivy Container Image Scan | PASS |
| Negative Security Gate Test | PASS |
| Amazon ECR Image Publication | PASS |
| Automated GitOps Update | PASS |
| Application Version Upgrade | PASS |
| GitOps Rollback | PASS |
| Application Endpoint | HTTP 200 |
| Health Endpoint | HTTP 200 |
| Metrics Endpoint | HTTP 200 |
| Prometheus Application Targets | 2/2 UP |
| Grafana Dashboard | PASS |

### Jenkins Build Results

| Build | Duration | Result |
|---|---|---|
| Build 1 | 67 seconds | SUCCESS |
| Build 2 | 29 seconds | SUCCESS |
| Build 3 | 29 seconds | SUCCESS |
| Build 4 | 30 seconds | SUCCESS |
| Build 5 | 28 seconds | SUCCESS |

These durations represent Jenkins pipeline execution times rather than complete end-to-end deployment latency.

## Project Demonstrations

### Jenkins CI Pipeline

![Jenkins Pipeline](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/31-jenkins-pipeline-success.png)

### Trivy Filesystem Security Scan

![Trivy Filesystem Scan](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/32a-trivy-filesystem-security-scan.png)

### Trivy Container Image Security Scan

![Trivy Image Scan](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/32b-trivy-docker-image-security-scan.png)

### Automated GitOps Update

![GitOps Update](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/33-jenkins-automated-gitops-update.png)

### Negative Security Gate Test

![Security Gate Test](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/38-trivy-negative-security-gate-test.jpeg)

### Grafana Application Monitoring

![Grafana Dashboard](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/37-grafana-application-monitoring-dashboard.png)

## Project Achievements

- Developed a containerized Python Flask application.
- Implemented automated application unit testing.
- Created an automated Jenkins CI pipeline.
- Integrated Trivy vulnerability scanning.
- Validated security gate enforcement.
- Published versioned container images to Amazon ECR.
- Implemented automated GitOps repository updates.
- Validated application deployment and rollback.
- Integrated Prometheus application metrics.
- Created application monitoring dashboards using Grafana.

## Project Status

| Component | Status |
|---|---|
| Application Development | Completed |
| Docker Containerization | Completed |
| Automated Unit Testing | Completed |
| Jenkins CI Pipeline | Completed |
| DevSecOps Security Gates | Completed |
| GitOps Deployment | Completed |
| Application Monitoring | Completed |
| AWS Resource Cleanup | Completed |

The AWS infrastructure was destroyed after successful project validation to avoid ongoing resource charges.

The application is not currently hosted on AWS but can be tested locally using Python or Docker.

## Known Limitations

- The application is a demonstration REST API.
- Unit testing covers two application endpoints.
- Authentication and database integration are not implemented.
- Application request counters can reset when containers restart.
- Security scanning enforces configured vulnerability thresholds rather than guaranteeing vulnerability-free software.
- Production HTTPS is not implemented.
- Exact end-to-end deployment latency and rollback downtime were not measured.
- The shared architecture diagram is illustrative; the infrastructure code and Kubernetes manifests are authoritative.

## Future Enhancements

- Additional automated unit and integration tests.
- Application authentication.
- SonarQube code quality analysis.
- Software Bill of Materials generation.
- Container image signing.
- Automated dependency updates.
- Advanced application security testing.
- Canary and blue-green deployments.

## Learning Outcomes

- Python application development.
- Automated application testing.
- Docker containerization.
- Jenkins pipeline development.
- DevSecOps vulnerability scanning.
- Container image versioning.
- Amazon ECR integration.
- Kubernetes application deployment.
- GitOps continuous deployment.
- Application release management.
- Prometheus metrics and Grafana monitoring.

## Author

**Berlin Jaish**

BE Cyber Security Engineering

Cloud, DevOps and Cloud Security Enthusiast

GitHub: [berlinjaish](https://github.com/berlinjaish)

---

Part of the Cloud-Native CI/CD Platform on AWS (DevSecOps + GitOps) portfolio project.
