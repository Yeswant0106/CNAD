# Kubernetes packaging and validation with Helm

[![Validate Helm charts](https://github.com/Yeswant0106/kubernetes-helm-deployment/actions/workflows/helm-deploy.yml/badge.svg?branch=main)](https://github.com/Yeswant0106/kubernetes-helm-deployment/actions/workflows/helm-deploy.yml)

Two labs show how to bundle a database dependency with an application and check Kubernetes manifests in GitHub Actions. You can run both checks locally with Git and Helm. No cluster is required.

## Run the labs

```sh
git clone https://github.com/Yeswant0106/kubernetes-helm-deployment.git
cd kubernetes-helm-deployment
```

### 1. Inspect a chart with a MySQL dependency

The [parent chart](Lab-01-Package-App-with-Helm/my-parent-chart) includes a packaged MySQL dependency. Compare the dependency in Chart.yaml with the version recorded in Chart.lock and the archive under charts/.

```sh
helm lint ./Lab-01-Package-App-with-Helm/my-parent-chart
```

### 2. Preview Kubernetes resources

```sh
helm lint ./Lab-07-CICD-with-Helm-Deploy/cicd-app
helm template cicd-release ./Lab-07-CICD-with-Helm-Deploy/cicd-app
```

With the default values, the output includes a ServiceAccount, Service, Deployment and Pod. To see how configuration affects the output, repeat the template command with `--set replicaCount=3` and inspect the Deployment's replicas field.

## What runs in GitHub Actions

The [workflow](.github/workflows/helm-deploy.yml) runs on pushes to main and manual dispatch. It lints both charts and renders Lab 07. No resources are applied to a cluster.
