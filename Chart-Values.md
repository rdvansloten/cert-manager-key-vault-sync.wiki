An overview of all configuration options available for the `cert-manager-key-vault-sync-chart` Helm Chart.

| Option                                  | Description                                                                |
| --------------------------------------- | -------------------------------------------------------------------------- |
| `image.repository`                      | The Docker image repository to use.                                        |
| `image.tag`                             | The image version to deploy.                                               |
| `image.pullPolicy`                      | Image pull policy (`Always`, `IfNotPresent`, `Never`).                     |
| `replicaCount`                          | Number of pod replicas. Only one is active at a time (leader election).    |
| `leaderElection.leaseDurationSeconds`   | How long a lease is valid before a follower may take over (default `60`).  |
| `leaderElection.renewIntervalSeconds`   | How often the leader renews its lease (default `15`). Keep well below the lease duration. |
| `certificates.annotation`               | The Kubernetes Secret annotation for the certificate name.                 |
| `certificates.useNamespaces`            | If `true`, appends the namespace to the certificate name.                  |
| `certificates.checkInterval`            | Interval (in seconds) to check for new certificates.                       |
| `certificates.filter`                   | Filters certificate names to sync. Wildcards by default; `regex:` prefix enables regex. Defaults to `*`. See [Certificate Name Filtering](#certificate-name-filtering). |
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
  repository: "your-container-registry/cert-manager-key-vault-sync"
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

## Certificate Name Filtering

`certificates.filter` controls which certificates are synced to Key Vault, matched
against the certificate name (the value of the `certificates.annotation` annotation).
It supports two modes:

### Wildcard (default)

Any value **without** a `regex:` prefix is treated as a shell-style wildcard
([`fnmatch`](https://docs.python.org/3/library/fnmatch.html)). This is the default
and is fully backwards compatible.

```yaml
certificates:
  filter: "*"              # sync everything (default)
  # filter: "*somedomain*" # sync any name containing "somedomain"
```

Wildcards can only express a single positive pattern. They cannot combine multiple
patterns or exclude names, so a filter like `*somedomain*` will also match unwanted
certificates such as `webhook-somedomain`.

### Regex

Prefix the value with `regex:` to match the name against a Python
[regular expression](https://docs.python.org/3/library/re.html) (using `re.search`,
so the pattern matches anywhere in the name unless anchored with `^`/`$`). This
enables OR-matching and exclusions:

```yaml
certificates:
  # Match certs for either domain
  filter: "regex:wildcard-(domainxyz|domainabc)"

  # Match wildcard certs but exclude anything containing "webhook"
  # filter: "regex:^(?!.*webhook).*wildcard.*"
```

> **Note**
> - Only a value starting with `regex:` triggers regex matching; everything else stays a wildcard.
> - If the regex is invalid, an error is logged at startup and **no certificates are synced**
>   until it is corrected (rather than silently syncing everything). Check the pod logs after
>   changing this value.

---

