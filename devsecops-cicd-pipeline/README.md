# End-to-End DevSecOps CI/CD Pipeline

Academic project (DevOps Practice, May 2026): a complete delivery chain for a React + Node.js/Express web app, from every `git push` to an automatic deployment on Kubernetes, with quality and security checks and cluster monitoring.

```
git push → GitHub Actions (CI) → Docker image on ghcr.io → ArgoCD → Kubernetes
```

**Stack:** GitHub Actions · ESLint · Jest · SonarCloud · Trivy · Docker · GitHub Container Registry · Kubernetes (Minikube) · ArgoCD · Prometheus · Grafana · Helm

![CI pipeline](screenshots/02-ci-pipeline-success.png)

## CI pipeline

Runs on every push to `main`, with two parallel jobs (frontend and backend):

1. Checkout and Node.js 18 setup
2. Install dependencies (`npm ci`)
3. Lint with ESLint
4. Automated tests with coverage (Jest)
5. Build the application
6. Build and push the Docker image to `ghcr.io`
7. Scan the image for CVEs with Trivy

## Security (DevSecOps)

- **SonarCloud:** Quality Gate passed, with A ratings in Security, Reliability and Maintainability.
- **Trivy:** each Docker image is scanned for known vulnerabilities after it is built.
- **Secrets:** tokens (`SONAR_TOKEN`, `GITHUB_TOKEN`) are stored in GitHub Secrets and never written in the code.

![SonarCloud](screenshots/04-sonarcloud-quality-gate.png)

## GitOps deployment

ArgoCD watches the `k8s/` folder and syncs the cluster automatically. Test: changing `replicas: 2` to `3` and pushing was enough; ArgoCD deployed the third pod with no `kubectl` command.

| ArgoCD: Healthy and Synced | Scaled to 3 replicas by GitOps |
|---|---|
| ![](screenshots/13-argocd-app-synced.png) | ![](screenshots/14-gitops-scale-to-3-replicas.png) |

## Monitoring

`kube-prometheus-stack` installed with Helm: Prometheus collects the cluster metrics and Grafana shows CPU, memory, disk and network.

![Grafana](screenshots/16-grafana-cpu-memory.png)

## Problems solved

| Problem | Fix |
|---|---|
| `ImagePullBackOff` on private images | Published the ghcr.io packages as public |
| Push to ghcr.io denied | Added `permissions: packages: write` to the workflow |
| Git token rejected for workflows | New token with `repo` and `workflow` scopes |
| No hardware virtualization for Minikube | `minikube start --driver=docker` |
| ESLint v10 incompatible with `.eslintrc.json` | Downgraded to ESLint v8 |

## Next improvements

Fail the pipeline on CRITICAL vulnerabilities, rotate secrets automatically, add Kubernetes Network Policies, version images with semantic tags, and centralize logs with Loki.
