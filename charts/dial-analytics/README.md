# dial-analytics

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.23.0](https://img.shields.io/badge/AppVersion-0.23.0-informational?style=flat-square)

Umbrella chart for DIAL Analytics services

## Components

| Alias | Component | Default |
| --- | --- | --- |
| `adas` | DIAL Analytics | Enabled |
| `enrichment` | Enrichment runner | Enabled |
| `mcp` | Analytics MCP | Enabled |

Each component is configured under its alias in `values.yaml` and uses the
`dial-extension` chart. No databases are included in the default installation.
The default MCP image is the stable `0.24.1` release; compatibility with the
other components must be verified for the deployment.

## Prerequisites

- Helm 3.8.0+
- A reachable PostgreSQL instance for analytics and enrichment (CI tests `postgres:16-alpine`)
- A reachable ClickHouse instance for analytics (CI tests `clickhouse/clickhouse-server:26.8`)

## Requirements

Kubernetes: `>=1.23.0-0`

| Repository | Name | Version |
|------------|------|---------|
| https://charts.dialx.ai | adas(dial-extension) | 3.2.1 |
| https://charts.dialx.ai | enrichment(dial-extension) | 3.2.1 |
| https://charts.dialx.ai | mcp(dial-extension) | 3.2.1 |
| oci://registry-1.docker.io/bitnamicharts | common | 2.31.4 |

### External services and configuration

The chart does not install databases or create their credentials. Before
installation, provision:

- PostgreSQL databases and users for ADAS and enrichment, with persistent
  storage and appropriate database privileges.
- A ClickHouse database and reader/writer users for ADAS. Grant the privileges
  required by the application version; the deployment reference uses separate
  read and write accounts.
- A reachable DIAL Core when using the source deployment's API-key integration.
  Enrichment also connects to ADAS for rule synchronization; its readiness
  depends on PostgreSQL and the first successful sync.

Configure these connections under the component aliases using Helm overrides:

| Component | Environment variables |
| --- | --- |
| `adas` | `POSTGRES_HOST`, `POSTGRES_DATABASE`, `POSTGRES_DATASOURCE_USERNAME`, `CLICKHOUSE_HOST`, `CLICKHOUSE_DATABASE`, `CLICKHOUSE_USER`, `CLICKHOUSE_WRITER_USER` |
| `enrichment` | `POSTGRES_HOST`, `POSTGRES_DATABASE`, `POSTGRES_DATASOURCE_USERNAME`, `ADAS_BASE_URL`, `DIAL_BASE_URL` |

For the source deployment's API-key validation, configure `API_KEY_ENABLED`,
`API_KEY_CORE_URL`, and `API_KEY_ROLES_MAPPING` as appropriate for each
component, and provide an authorized identity for enrichment. If OIDC is used,
configure a trusted identity provider, its issuer and keys, audience, claims,
and role mappings. These integrations require reachable external services.

Provide sensitive values through Kubernetes Secrets, for example via each
alias's `extraEnvVarsSecret`. The deployment references use these keys:

| Component | Secret keys |
| --- | --- |
| `adas` | `POSTGRES_DATASOURCE_PASSWORD`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_WRITER_PASSWORD` |
| `enrichment` | `POSTGRES_DATASOURCE_PASSWORD` |

Additional secrets may be required for authentication or enabled features;
consult the component documentation for the deployed version. The MCP image
may also require additional configuration.

Managed databases can be used instead of installing database operators. If
reproducing the reference deployment's database resources, install compatible
ClickHouse and CloudNativePG operators and CRDs; its backup configuration also
requires the Barman Cloud plugin and object storage. Monitoring, blob storage,
and ingress controllers are needed only when those integrations are enabled.

The reference deployments use development images; verify configuration and
compatibility against the versions selected in this chart.

HTTP ingress is disabled by default. Configure each component's `ingress` values
(e.g. `adas.ingress`) to enable the dependency's HTTP ingress. ADAS also exposes
its gRPC port through the Kubernetes Service. To expose it separately, enable
`adas.grpcIngress` and configure a gRPC-capable ingress controller, hostname and TLS.
For example, with an NGINX controller:

```yaml
adas:
  grpcIngress:
    enabled: true
    ingressClassName: nginx
    hosts:
      - grpc.example.com
    annotations:
      nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
    tls:
      - hosts: [grpc.example.com]
        secretName: grpc-example-com-tls
```

Controller-specific configuration may differ. Use separate ingress resources for
HTTP and gRPC when the controller applies the backend protocol per ingress. Check
the dependency's inherited NetworkPolicy settings for your cluster.

## Installing the Chart

From the chart directory:

```console
helm dependency update .
helm upgrade --install dial-analytics . --namespace dial-analytics --create-namespace
```

Supply environment-specific settings using normal Helm overrides before use.

## Uninstalling the Chart

```console
helm delete dial-analytics --namespace dial-analytics
```

## Parameters

See the [dial-extension chart](https://github.com/epam/ai-dial-helm/tree/main/charts/dial-extension)
for additional settings available under each component alias.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| adas.commonLabels."app.kubernetes.io/component" | string | `"analytics"` |  |
| adas.enabled | bool | `true` | Enable/disable DIAL Analytics |
| adas.extraContainerPorts[0].containerPort | int | `32010` |  |
| adas.extraContainerPorts[0].name | string | `"grpc"` |  |
| adas.grpcIngress | object | `{"annotations":{},"enabled":false,"extraPaths":[],"extraRules":[],"hosts":["dial-extension.local"],"ingressClassName":"","path":"/","pathType":"Prefix","serviceName":"","servicePort":"","tls":[]}` | Optional separate ingress for the ADAS gRPC service. |
| adas.grpcIngress.annotations | object | `{}` | Controller-specific annotations, such as a gRPC backend protocol. |
| adas.grpcIngress.enabled | bool | `false` | Enable the ADAS gRPC ingress. |
| adas.grpcIngress.extraPaths | list | `[]` | Additional paths for each host. |
| adas.grpcIngress.extraRules | list | `[]` | Additional ingress rules. |
| adas.grpcIngress.hosts | list | `["dial-extension.local"]` | Hostnames for the gRPC ingress. |
| adas.grpcIngress.ingressClassName | string | `""` | Ingress class for gRPC traffic. |
| adas.grpcIngress.path | string | `"/"` | Path for gRPC traffic. |
| adas.grpcIngress.pathType | string | `"Prefix"` | Path type for the ingress. |
| adas.grpcIngress.serviceName | string | `""` | Override the backend service name. |
| adas.grpcIngress.servicePort | string | `""` | Override the backend service port (name or number); defaults to 32010. |
| adas.grpcIngress.tls | list | `[]` | TLS configuration for the gRPC ingress. |
| adas.image.registry | string | `"ghcr.io"` |  |
| adas.image.repository | string | `"epam/ai-dial-analytics"` |  |
| adas.image.tag | string | `"0.23.0"` |  |
| adas.livenessProbe.enabled | bool | `true` |  |
| adas.livenessProbe.httpGet.path | string | `"/actuator/health"` |  |
| adas.readinessProbe.enabled | bool | `true` |  |
| adas.readinessProbe.httpGet.path | string | `"/actuator/health"` |  |
| adas.resourcesPreset | string | `"medium"` |  |
| adas.service.extraPorts[0].name | string | `"grpc"` |  |
| adas.service.extraPorts[0].port | int | `32010` |  |
| adas.service.extraPorts[0].protocol | string | `"TCP"` |  |
| adas.service.extraPorts[0].targetPort | string | `"grpc"` |  |
| adas.startupProbe.enabled | bool | `true` |  |
| adas.startupProbe.httpGet.path | string | `"/actuator/health"` |  |
| enrichment.commonLabels."app.kubernetes.io/component" | string | `"enrichment"` |  |
| enrichment.enabled | bool | `true` | Enable/disable DIAL Analytics enrichment |
| enrichment.image.registry | string | `"ghcr.io"` |  |
| enrichment.image.repository | string | `"epam/ai-dial-analytics-enrichment-runner"` |  |
| enrichment.image.tag | string | `"0.23.0"` |  |
| enrichment.livenessProbe.enabled | bool | `true` |  |
| enrichment.livenessProbe.failureThreshold | int | `6` |  |
| enrichment.livenessProbe.httpGet.path | string | `"/actuator/health/liveness"` |  |
| enrichment.livenessProbe.timeoutSeconds | int | `5` |  |
| enrichment.readinessProbe.enabled | bool | `true` |  |
| enrichment.readinessProbe.httpGet.path | string | `"/actuator/health/readiness"` |  |
| enrichment.readinessProbe.timeoutSeconds | int | `5` |  |
| enrichment.resourcesPreset | string | `"medium"` |  |
| enrichment.startupProbe.enabled | bool | `true` |  |
| enrichment.startupProbe.failureThreshold | int | `30` |  |
| enrichment.startupProbe.httpGet.path | string | `"/actuator/health/readiness"` |  |
| enrichment.startupProbe.initialDelaySeconds | int | `15` |  |
| extraDeploy | list | `[]` | Additional Kubernetes resources rendered by the umbrella chart. |
| mcp.commonLabels."app.kubernetes.io/component" | string | `"mcp"` |  |
| mcp.containerPorts.http | int | `8000` |  |
| mcp.customLivenessProbe.failureThreshold | int | `3` |  |
| mcp.customLivenessProbe.periodSeconds | int | `10` |  |
| mcp.customLivenessProbe.tcpSocket.port | string | `"http"` |  |
| mcp.customLivenessProbe.timeoutSeconds | int | `3` |  |
| mcp.customReadinessProbe.failureThreshold | int | `3` |  |
| mcp.customReadinessProbe.periodSeconds | int | `10` |  |
| mcp.customReadinessProbe.tcpSocket.port | string | `"http"` |  |
| mcp.customReadinessProbe.timeoutSeconds | int | `3` |  |
| mcp.customStartupProbe.failureThreshold | int | `24` |  |
| mcp.customStartupProbe.periodSeconds | int | `5` |  |
| mcp.customStartupProbe.tcpSocket.port | string | `"http"` |  |
| mcp.customStartupProbe.timeoutSeconds | int | `3` |  |
| mcp.enabled | bool | `true` | Enable/disable DIAL Analytics MCP |
| mcp.env.FASTMCP_PORT | string | `"8000"` |  |
| mcp.image.registry | string | `"ghcr.io"` |  |
| mcp.image.repository | string | `"epam/ai-dial-analytics-mcp"` |  |
| mcp.image.tag | string | `"0.24.1"` |  |
| mcp.resourcesPreset | string | `"small"` |  |

## Validation

```console
helm dependency update .
helm lint .
helm template dial-analytics . --namespace dial-analytics
git diff --check
```
