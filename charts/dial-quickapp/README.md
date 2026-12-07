# dial-quickapp

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.14.2](https://img.shields.io/badge/AppVersion-0.14.2-informational?style=flat-square)

Umbrella chart for DIAL Quick Apps services

## Components

| Alias | Component | Default |
| --- | --- | --- |
| `frontend` | Quick Apps frontend | Enabled |
| `backend` | Quick Apps backend | Enabled |

No other workloads or databases are included. Each component is a separate
`dial-extension` dependency, configured under its alias in `values.yaml`.
The frontend image is `epam/ai-dial-quickapps-frontend:0.4.0` and the backend
image is `epam/ai-dial-quickapps-backend:0.14.2`; both inherit Docker Hub from
the `dial-extension` default.

Liveness and readiness probes are enabled and inherit `/health`. The frontend
image's health endpoint defaults to `/api/health`; override both frontend probe
paths to match the configured `API_PREFIX` before deployment. The frontend uses
the `small` resource preset and the
backend uses `medium`; review sizing for the workload.

## Prerequisites

- Helm 3.8.0+
- An ingress controller, if ingress is enabled

## Requirements

Kubernetes: `>=1.23.0-0`

| Repository | Name | Version |
|------------|------|---------|
| https://charts.dialx.ai | frontend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | backend(dial-extension) | 3.1.1 |
| oci://registry-1.docker.io/bitnamicharts | common | 2.31.4 |

A functioning deployment requires external application configuration and
services. The backend requires `DIAL_URL` pointing to DIAL Core. The frontend
requires `DIAL_CORE_URL`, `AUTH_SESSION_SECRET`, `AUTH_CALLBACK_BASE_URL`,
`CORS_ORIGIN`, and authentication provider configuration. Consult the
[frontend documentation](https://github.com/epam/ai-dial-quickapps-frontend)
and [backend configuration](https://github.com/epam/ai-dial-quickapps-backend/blob/development/CONFIGURATION.md)
for their current requirements. Provide credentials through existing Kubernetes
Secrets and normal Helm overrides; do not commit secret values. Configure
registry credentials separately if the image registry requires them.

Ingress is disabled by the dependency default. The dependency defaults also
include a permissive NetworkPolicy; review them for your cluster. This chart
does not configure public URLs, ingress, cloud integrations, or application
environment variables by default.

## Installing the Chart

```bash
helm dependency update .
helm upgrade --install dial-quickapp . --namespace dial-quickapp --create-namespace
```

Run these commands from this chart directory. Supply normal Helm overrides for
your environment. The repository's existing chart-testing GitHub Actions
workflow provides CI; this chart does not add a separate GitLab pipeline.

## Validation

```bash
helm dependency update .
helm lint .
helm template dial-quickapp . --namespace dial-quickapp
git diff --check
```

## Uninstalling the Chart

```bash
helm delete dial-quickapp --namespace dial-quickapp
```

## Parameters

Values are configured under the `frontend` and `backend` aliases. See the
[dial-extension chart](https://github.com/epam/ai-dial-helm/tree/main/charts/dial-extension)
for additional parameters.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| backend.commonLabels."app.kubernetes.io/component" | string | `"backend"` |  |
| backend.enabled | bool | `true` | Enable/disable ai-dial-quickapps-backend |
| backend.image.repository | string | `"epam/ai-dial-quickapps-backend"` |  |
| backend.image.tag | string | `"0.14.2"` |  |
| backend.livenessProbe.enabled | bool | `true` |  |
| backend.readinessProbe.enabled | bool | `true` |  |
| backend.resourcesPreset | string | `"medium"` |  |
| extraDeploy | list | `[]` | Additional Kubernetes resources rendered by the umbrella chart. |
| frontend.commonLabels."app.kubernetes.io/component" | string | `"frontend"` |  |
| frontend.enabled | bool | `true` | Enable/disable ai-dial-quickapps-frontend |
| frontend.image.repository | string | `"epam/ai-dial-quickapps-frontend"` |  |
| frontend.image.tag | string | `"0.4.0"` |  |
| frontend.livenessProbe.enabled | bool | `true` |  |
| frontend.readinessProbe.enabled | bool | `true` |  |
| frontend.resourcesPreset | string | `"small"` |  |
