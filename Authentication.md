## Workload Identity

When authenticating using Workload Identity, a Managed Identity (User Assigned Identity) has to exist in Azure with the correct permissions. The Managed Identity requires Key Vault Certificates Officer at the least, allowing it to read and write Key Vault Certificates.

```sh
az identity create \
  --resource-group "cert-manager-key-vault-sync" \
  --name "cert-manager-key-vault-sync"
```

Use the Client ID for the Managed Identity in [values.yaml](../blob/main/charts/cert-manager-key-vault-sync/values.yaml).

```yaml
azure:
  keyVaultName: "your-key-vault-here"
  workloadIdentity:
    clientId: "client-id-here"
    subscriptionId: "00000000-00000000-00000000-00000000"
    tenantId: "00000000-00000000-00000000-00000000"
```

In order to allow communication from/to Azure Kubernetes Service, a Federated Credential has to be created. First, retrieve the OIDC Cluster issuer URL from your Azure Kubernetes Service.

```sh
az aks show --name "your-cluster-name" \
  --resource-group "your-cluster-resource-group" \
  --query "oidcIssuerProfile.issuerUrl" \
  --output "tsv"
```

Now, create a federated credential. Don't forget the trailing `/` behind the URL, or this won't authenticate!

```sh
az identity federated-credential create \
  --name "cert-manager-key-vault-sync" \
  --identity-name "cert-manager-key-vault-sync" \
  --resource-group "cert-manager-key-vault-sync" \
  --issuer "https://your-oidc-cluster-issuer-url-here/" \
  --subject "system:serviceaccount:cert-manager-key-vault-sync:cert-manager-key-vault-sync" \
  --audiences "api://AzureADTokenExchange"
```

## Service Principal

When authenticating using a Service Principal, please make sure a Kubernetes Secret exists in this format, in the same Namespace. The `clientSecret` field is set to the password of the Service Principal. Reference the name of the Secret in [values.yaml](./charts/cert-manager-key-vault-sync/values.yaml), under `workloadIdentity.clientSecret`.

You may generate a Service Principal using Azure CLI:

```sh
az ad sp create-for-rbac \
  --name "cert-manager-keyvault-sync" \
  --role "Key Vault Certificates Officer" \
  --scopes "/subscriptions/YOUR-SUBSCRIPTION-ID-HERE"
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cert-manager-key-vault-sync-secret
  namespace: cert-manager-key-vault-sync
type: Opaque
stringData:
  clientSecret: client-secret-here
```

```yaml
azure:
  keyVaultName: "your-key-vault-here"
  workloadIdentity:
    clientId: "00000000-00000000-00000000-00000000"
    subscriptionId: "00000000-00000000-00000000-00000000"
    tenantId: "00000000-00000000-00000000-00000000"
    clientSecret: "cert-manager-key-vault-sync-secret
```