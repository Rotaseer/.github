<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rotaseer/.github/main/profile/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Rotaseer/.github/main/profile/logo.svg" alt="Rotaseer" width="300">
  </picture>
</p>

<p align="center">Rotate Kubernetes secrets and prove every app picked up the new version.</p>

<p align="center">
  <a href="https://riseagain-digital.github.io/rotaseer-demo/">Live demo</a> ·
  <a href="https://riseagain-digital.github.io/rotaseer-demo/presentation/">Slides</a> ·
  <a href="https://github.com/Rotaseer/Controller#quick-start">Quick start</a>
</p>

Rotaseer works on top of External Secrets Operator, with no access to Secret values, or replaces it and syncs secrets from AWS Secrets Manager, Azure Key Vault, HashiCorp Vault and Google Secret Manager itself. For each credential it shows which workloads read it, gives an ordered rotation plan, and grades every consumer from A to D on proof that it runs the new version. The old version is retired only when every consumer is proven. Secret values never reach the dashboard, status, events or logs.

| Repo | What it is |
| --- | --- |
| [Controller](https://github.com/Rotaseer/Controller) | The sync controller, the API server, the CRDs and the Helm chart |
| [UI](https://github.com/Rotaseer/UI) | The dashboard and the public demo |
| [CLI-v2](https://github.com/Rotaseer/CLI-v2) | The `rotaseer` CLI: encrypt files with age, write new secret versions, convert External Secrets Operator manifests |

Install:

```sh
helm upgrade --install rotaseer oci://ghcr.io/rotaseer/charts/rotaseer \
  --namespace rotaseer --create-namespace --set 'namespaces={your-app-namespace}'
```

All code is open source under Apache-2.0. Report security issues privately through the Security tab of the affected repo.
