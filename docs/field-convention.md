# Field Convention

This POC standardizes resource fields at collector gateways so local and global views remain consistent.

## Required Resource Fields

| Field | Description | Example |
|---|---|---|
| `service.name` | Logical service name | `checkout-api` |
| `service.namespace` | Service namespace/domain | `commerce` |
| `service.version` | Service version | `1.2.3` |
| `deployment.environment` | Runtime environment | `poc` |
| `region` | Source region | `cn-test` / `os-test` / `global` |
| `cluster` | Source cluster or VM group | `cn-poc-cluster` |
| `team` | Owning team | `observability` |
| `tenant` | Tenant/project boundary | `demo` |
| `data.classification` | Data sensitivity level | `public` / `internal` / `restricted` |

## Default Recommended Values

- CN region: `cn-test`
- OS region: `os-test`
- Global region: `global`
- environment: `poc`
- tenant: `demo`
- team: `observability`

## Classification Enum

- `public`: safe for broad operational visibility
- `internal`: operational data for internal users only
- `restricted`: sensitive data; avoid cross-region/global exposure

## Pipeline Enforcement Notes

- Node collectors perform only lightweight enrichment and batching.
- Region gateways perform canonical field completion (`region`, `deployment.environment`, `cluster`, `tenant`, `team`, `data.classification`) plus sanitization/sampling.
- Global gateway applies final normalization and exports only whitelisted logs, while retaining full metrics and sampled traces.
