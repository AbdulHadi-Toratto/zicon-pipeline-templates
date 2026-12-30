# ZiCON Pipeline Templates

Centralized, reusable DevSecOps and GitOps pipeline templates for **ZiCON Developer Cloud**.

This repository serves as the single source of truth for **Dockerfiles**, **Kubernetes deployment manifests**, and **reusable GitHub Actions workflows**. When a user creates or pushes a project in **ZiCON IDE**, the IDE injects the matching templates and a lightweight caller file into the user's repository—enabling automated build, scan, and GitOps deployment without manual CI/CD setup.

---

## Repository Structure

```text
zicon-pipeline-templates/
├── .github/
│   └── workflows/
│       └── reusable-frontend-gitops.yml   # Master reusable CI/CD + GitOps workflow
├── caller-examples/
│   └── zicon-deploy.yml                   # Template caller file injected into user repos
├── dockerfiles/
│   ├── react-vite.Dockerfile              # Static Nginx (Port 80)
│   ├── vue3.Dockerfile                    # Static Nginx (Port 80)
│   ├── angular.Dockerfile                 # Static Nginx (Port 80)
│   ├── nextjs.Dockerfile                  # Node.js SSR server (Port 3000)
│   └── sveltekit.Dockerfile               # Node.js SSR server (Port 3000)
└── k8s/
    ├── frontend-deployment.yml            # Base Kubernetes Deployment for frontend apps
    └── backend-deployment.yml             # Base Kubernetes Deployment for backend APIs
