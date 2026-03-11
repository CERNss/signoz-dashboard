# OS Region Gateway

## Role

- Receives data from `OS/node-collector`
- Completes normalized fields (`region`, `deployment.environment`, `cluster`, `tenant`, `team`, `data.classification`)
- Applies trace sampling policy:
  - keep all error traces
  - keep all slow traces
  - keep low-rate normal traces
- Applies log governance (redaction + whitelist marker)
- Dual exports to:
  - `OS/signoz`
  - `global/global-gateway`

## Start

```bash
cp ../.env.example ../.env
docker compose up -d
```

## Dependency

- `OS/signoz` collector OTLP endpoint reachable (`LOCAL_SIGNOZ_OTLP_ENDPOINT`)
- `global/global-gateway` OTLP endpoint reachable (`GLOBAL_GATEWAY_OTLP_ENDPOINT`)

## Verify

- OTLP ingest open on `REGION_GATEWAY_OTLP_GRPC_PORT` / `REGION_GATEWAY_OTLP_HTTP_PORT`
- Outbound exporter activity in `docker logs os-region-gateway`
