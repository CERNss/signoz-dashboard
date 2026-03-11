# OS Node Collector

## Role

- Ingest OTLP traces/metrics/logs from apps
- Optional lightweight host/file log ingestion
- Lightweight enrichment + batch only
- Forward only to `OS/region-gateway`

## Start

```bash
cp ../.env.example ../.env
docker compose up -d
```

## Dependency

- Requires `OS/region-gateway` OTLP endpoint to be reachable (`REGION_GATEWAY_OTLP_ENDPOINT`)

## Verify

- OTLP gRPC listen: `${OTLP_GRPC_PORT}`
- OTLP HTTP listen: `${OTLP_HTTP_PORT}`
- Check logs: `docker logs os-node-collector`
