# Kubeflow + ArgoCD Blueprint

A declarative GitOps reference repository showing how platform teams govern **Kubeflow** workloads on Kubernetes using **ArgoCD**.

This repository accompanies the *Data Dystopia* architecture series, specifically [Governing Kubeflow with ArgoCD](https://datadystopia.substack.com/).

## Why Two Control Planes?

Running AI and ML workloads on shared Kubernetes clusters often splits teams into two disconnected worlds: versioned platform infrastructure on one side, and ad-hoc notebooks or manual `kubectl apply` commands on the other.

This blueprint separates ownership cleanly using ArgoCD `AppProject` boundaries:

1. **Platform Control Plane (`platform/`):** Managed by platform engineers. Enforces namespace isolation, Pod Security Standards, network policies, and GPU/compute quotas before workloads run.
2. **Workload Control Plane (`workloads/`):** Managed via pull requests by ML and application teams. Declares distributed training runs (`TrainJob`) and model serving endpoints (`InferenceService`) without granting cluster-admin access.

## Repository Structure

- `argocd/projects/`: Least-privilege `AppProject` definitions separating platform components from team namespaces.
- `argocd/apps/`: ArgoCD `Application` manifests with automated sync, drift self-healing, and safe pruning.
- `platform/`: Cluster guardrails (namespaces, `ResourceQuota`, `NetworkPolicy`).
- `workloads/`: Declarative Kubeflow Trainer (`TrainJob`) and KServe (`InferenceService`) definitions.

## Quickstart (Local Kind / Minikube Cluster)

1. Install ArgoCD into your cluster:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```

2. Apply the ArgoCD projects and applications:

```bash
kubectl apply -f argocd/projects/
kubectl apply -f argocd/apps/
```

3. Inspect sync and health status:

```bash
kubectl get applications -n argocd
```

## Design Rules

- **No model weights in Git:** Checkpoints and datasets live in object storage (`S3` / `GCS` / `MinIO`). Git tracks only declarative Kubernetes manifests, image digests, and storage URIs.
- **Explicit resource bounds:** Every training namespace enforces CPU, memory, and GPU `ResourceQuota` limits to prevent runaway compute costs.
- **Pull-request promotion:** Updating a model version or rollout traffic split happens through a reviewed Git commit rather than manual cluster edits.
