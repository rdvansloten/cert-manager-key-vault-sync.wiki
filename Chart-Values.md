An overview of all configuration options available for the `cert-manager-key-vault-sync-chart` Helm Chart.

| Option                                  | Description                                                                |
| --------------------------------------- | -------------------------------------------------------------------------- |
| `image.repository`                      | The Docker image repository to use.                                        |
| `image.tag`                             | The image version to deploy.                                               |
| `image.pullPolicy`                      | Image pull policy (`Always`, `IfNotPresent`, `Never`).                     |
| `replicaCount`                          | Number of pod replicas.                                                    |
| `certificates.annotation`               | The Kubernetes Secret annotation for the certificate name.                 |
| `certificates.useNamespaces`            | If `true`, appends the namespace to the certificate name.                  |
| `certificates.checkInterval`            | Interval (in seconds) to check for new certificates.                       |
| `certificates.filter`                   | Filters certificate names to sync. Supports wildcards and defaults to '\*' |
| `prometheus.enabled`                    | Enables Prometheus metrics collection.                                     |
| `azure.keyVaultName`                    | The name of the Azure Key Vault (not the full URI).                        |
| `azure.workloadIdentity.clientId`       | The Client ID of the Azure Managed Identity.                               |
| `azure.workloadIdentity.subscriptionId` | Azure Subscription ID.                                                     |
| `azure.workloadIdentity.tenantId`       | Azure Tenant ID.                                                           |
| `azure.workloadIdentity.clientSecret`   | (Optional) Kubernetes Secret storing the Service Principal password.       |
| `imagePullSecrets`                      | List of Kubernetes secrets for private image registries.                   |
| `loggingLevels.default`                 | Logging level for the application (`DEBUG`, `INFO`, `WARNING`, `ERROR`).   |
| `loggingLevels.azure`                   | Logging level for Azure SDK components.                                    |
| `resources.requests.cpu`                | Minimum CPU requested (`50m` by default).                                  |
| `resources.requests.memory`             | Minimum memory requested (`128Mi` by default).                             |
| `resources.limits.cpu`                  | Maximum CPU allocated (`200m` by default).                                 |
| `resources.limits.memory`               | Maximum memory allocated (`256Mi` by default).                             |
| `versionCheck.enabled`                  | Enables automatic version checking.                                        |
| `versionCheck.interval`                 | Interval (in seconds) for checking for updates (default: `86400`).         |
| `versionCheck.github_repository_owner`  | GitHub username or organization name.                                      |
| `versionCheck.github_repository_name`   | GitHub repository name for version checks.                                 |
| `nodeSelector`                          | Assigns pods to specific nodes.                                            |
| `tolerations`                           | Allows pods to run on tainted nodes.                                       |
| `affinity`                              | Defines affinity rules for pod scheduling.                                 |


---

## Modifying Configuration

To modify these settings, create a `values.yaml` file and override the defaults.

Example:

```yaml
image:
  repository: "your-dockerhub-username/cert-manager-key-vault-sync"
  tag: "latest"

certificates:
  checkInterval: 300
  useNamespaces: "true"

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
