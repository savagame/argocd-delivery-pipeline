# argocd-delivery-pipeline

## Why Argo Rollouts?

The standard K8s Deployment object only gives us the ability for the RollingUpdate strategy, which supports basic safety requirements during an update of a deployment such as a readiness probe. The rolling update strategy has many limitations though:

```
- There is no way to control how fast or slow we can make a rollout.
- Not able to have traffic switch in a newer version for cases such as canary or blue-green.
- There is no input by metrics that we can use for the rollout.
- Only the ability to halt the progression but there is no way to automatically abort and roll back an update.
```

![Rollouts](imgs/Screenshot_5.png)
![SecretStore](imgs/Screenshot_6.png)

## Keeping secrets safe

The most secure way to store them is to keep them in a secret management tool such as Vault, AWS Secrets Manager, Azure Key Vault, or Google’s Secret Manager. But how can you do this integration with Kubernetes Secrets and a declarative manifest and utilize GitOps practices?

There is a tool called External Secrets Operator. As the K8s operator is designed for automation, External Secrets Operator more specifically will synchronize secrets from external APIs such as AWS Secret Manager, Vault, and a couple of others into Kubernetes Secret resources.

![SecretStore](imgs/Screenshot_4.png)
