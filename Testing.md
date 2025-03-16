This document provides a step-by-step guide for testing cert-manager-key-vault-sync, including:

- Building and pushing the Docker image to your own Docker Hub account
- Deploying the Terraform infrastructure for testing
- Running integration tests

## Prerequisites

Ensure you have the following:

- **Docker Desktop** or alternatives
- **Docker Hub** access or another public registry provider
- **Git**
- **Helm**
- **kubectl**
- **Terraform**
- **Azure CLI**
- An Azure account

## Build the Docker image

The application is packaged as a Docker container. Follow these steps to build the image locally.

Clone the repository:

```sh
git clone https://github.com/your-username/cert-manager-key-vault-sync.git
cd cert-manager-key-vault-sync
```

Build the Docker image:

```sh
docker build -t cert-manager-key-vault-sync:latest .
```

Verify the image:

```sh
docker images | grep cert-manager-key-vault-sync
```

Run the container:

```sh
docker run --rm cert-manager-key-vault-sync:latest
```

## Publish the Docker image

- Create a Docker Hub account at [hub.docker.com](https://hub.docker.com) or similar alternative
- Log in to Docker Hub:
  - Run `docker login`
- Tag the image with your Docker Hub username: 
  - Run `docker tag cert-manager-key-vault-sync:latest your-dockerhub-username/cert-manager-key-vault-sync:latest`
- Push the image to Docker Hub:
  - Run `docker push your-dockerhub-username/cert-manager-key-vault-sync:latest`
- Verify the upload:
  - Run `docker pull your-dockerhub-username/cert-manager-key-vault-sync:latest`

## Run Terratest

A Terraform test environment is provided in the test/ folder. Follow these steps to deploy it.

- Log into Azure: `az login`
- Adjust the Terraform vars in `./test/terraform/terraform.auto.tfvars`:
  - Set `docker_registry` to your registry name (e.g. `registry-1.docker.io`)
  - Set `docker_repository` to your repository (e.g. `yourname/cert-manager-key-vault-sync`)
- Switch to the test directory using `cd ./test`
- Execute the Terratest using `go test -v -timeout 60m`

### Terratest workings

Running the test will execute a number of steps:

- Sets up a Resource Group
- Sets up Azure Kubernetes Service (AKS) with Workload Identity and `Standard_DS2_v2` SKU VMs
- Sets up a Key Vault to sync certificates to
- Installs a dummy cert-manager certificate in a Kubernetes Secret
- Helm installs `kube_prometheus_stack` to test if metrics truly arrive
- Helm installs `cert-manager-key-vault-sync`
- Sets up port forwarding to Prometheus
- Checks if `certificate_sync_total` == 1 (must match the amount of dummy certificates)
- Expects a JSON response back from Prometheus:
```json
{
  "status": "success",
  "data": {
    "result": [
      {
        "metric": { "name": "certificate_sync_total" },
        "value": [1699999999, "1"]
      }
    ]
  }
}
```
