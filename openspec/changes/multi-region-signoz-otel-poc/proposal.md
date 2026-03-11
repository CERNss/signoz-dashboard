## Why

The team needs a runnable proof of concept to validate a strict, multi-region observability architecture for SigNoz and OpenTelemetry using only Docker Compose on three VMs. This change is needed now to de-risk cross-region data governance, forwarding boundaries, and field standardization before any production-oriented rollout.

## What Changes

- Introduce a new `observability-poc/` project layout with separated CN, OS, and Global region responsibilities, each with independent deployment units.
- Define and enforce a layered telemetry flow where applications send data only to node collectors, node collectors forward only to region gateways, and region gateways fan out to local SigNoz and Global gateway.
- Add complete, runnable OTel Collector configurations for node collectors, region gateways, and global gateway, including enrichment, memory/batch controls, trace sampling, and log governance.
- Add environment-driven Docker Compose packaging for each deployable directory, including explicit ports, volumes, restart policies, environment variables, and region-scoped networks.
- Add shared documentation for topology, deployment order, and unified field conventions across all regions.
- Define global-view policy boundaries so Global receives aggregated metrics, sampled traces, and whitelisted logs only, while local regions retain full troubleshooting visibility.

## Capabilities

### New Capabilities

- `multi-region-observability-topology`: Define required three-region architecture, data-flow boundaries, and VM role separation for CN, OS, and Global.
- `collector-tiered-ingestion-routing`: Define mandatory App -> node collector -> region gateway -> local SigNoz and region gateway -> global gateway -> global SigNoz routing with prohibition of direct App-to-gateway/SigNoz paths.
- `region-gateway-governance-controls`: Define required enrichment fields, trace sampling policy (error/slow full retention + low-rate normal), and log sanitization/whitelist behavior.
- `docker-compose-regional-packaging`: Define required directory structure and independently runnable Compose stacks for node collectors, gateways, and each region-local/global SigNoz deployment.
- `observability-field-convention-contract`: Define required resource field schema, default values, and environment variable contracts shared across CN/OS/Global.

### Modified Capabilities

- None. No existing capabilities under `openspec/specs/` are being modified in this change.

## Impact

- Affected systems: local Docker Compose deployments across three VMs, OTel Collector data plane, and three isolated SigNoz stacks.
- Affected code/config areas: new `observability-poc/` files (compose YAML, collector YAML, env examples, and docs) plus corresponding OpenSpec specs/design/tasks artifacts.
- Operational impact: introduces explicit deployment order and validation checkpoints; improves boundary clarity between local troubleshooting data and global aggregated observability views.
- Dependency impact: relies on Docker/Compose, OpenTelemetry Collector images, and SigNoz container stack components; no Kubernetes/CI/CD scope changes in this proposal.
