# Multi-Region SigNoz + OpenTelemetry POC (Docker Compose)

This project is a 3-VM observability POC that validates strict layering and governance:

- Unified field conventions across regions
- App traffic goes to node collector first
- Per-region independent gateways and SigNoz stacks
- Region gateway dual-write to local SigNoz and Global gateway
- Global shows only aggregated metrics, sampled traces, and whitelisted logs

## Topology

Required flow:

`App -> node collector -> region gateway -> local SigNoz`

`region gateway -> global gateway -> global SigNoz`

Direct `App -> gateway` and `App -> SigNoz` are forbidden by architecture and deployment practice.

For a detailed text topology, see `docs/topology.md`.

## Directory Layout

- `docs/`: architecture and deployment documentation
- `builder/shared/`: shared env template and base collector templates
- `builder/CN/`: CN region deployment units (`node-collector`, `region-gateway`, `signoz`)
- `builder/OS/`: OS region deployment units (`node-collector`, `region-gateway`, `signoz`)
- `builder/global/`: Global deployment units (`global-gateway`, `signoz`)

## VM Roles

- CN VM: runs `builder/CN/signoz`, `builder/CN/region-gateway`, `builder/CN/node-collector`
- OS VM: runs `builder/OS/signoz`, `builder/OS/region-gateway`, `builder/OS/node-collector`
- Global VM: runs `builder/global/signoz`, `builder/global/global-gateway`

## Startup Order

Follow `docs/deployment-order.md` exactly:

1. Start all three SigNoz stacks (CN, OS, Global)
2. Start CN/OS region gateways and global gateway
3. Start CN/OS node collectors
4. Point apps to CN/OS node collectors only

## Verification Checklist

1. SigNoz UIs reachable (`CN:3301`, `OS:3302`, `Global:3303` by default)
2. CN/OS node collectors receive OTLP traffic from apps (`4317/4318`)
3. CN/OS region gateways receive from node collectors (`5317/5318`)
4. CN/OS local SigNoz show full troubleshooting data
5. Global SigNoz shows only sampled traces + all metrics + whitelisted logs
6. Sensitive log fields are redacted/removed before Global ingest

## Common Troubleshooting

- Endpoint mismatch: verify `.env` values for `REGION_GATEWAY_OTLP_ENDPOINT`, `GLOBAL_GATEWAY_OTLP_ENDPOINT`, `LOCAL_SIGNOZ_OTLP_ENDPOINT`
- Cross-VM networking: ensure firewall/security groups allow required ports between VMs
- No data in Global: check `ingest.layer=region-gateway` and `log.allow_global=true` behavior in gateway configs
- Port collisions: if services share a VM, keep the provided distinct host ports
- Collector startup errors: check YAML syntax and env variable expansion in each `collector.yaml`

## Field Conventions

Required normalized resource fields are documented in `docs/field-convention.md` and are enforced in gateway collector configs:

- `service.name`, `service.namespace`, `service.version`
- `deployment.environment`, `region`, `cluster`, `team`, `tenant`, `data.classification`
