# Global Gateway

## Role

- Receives telemetry only from CN/OS region gateways
- Applies final standardization
- Preserves full metrics and already-sampled traces
- Exports only whitelisted logs to global SigNoz
- Exports all accepted telemetry to `global/signoz`

## Start

```bash
cp ../.env.example ../.env
docker compose up -d
```

## Dependency

- Requires `global/signoz` OTLP endpoint reachable (`LOCAL_SIGNOZ_OTLP_ENDPOINT`)
- CN/OS region gateways should point to this gateway OTLP endpoint

## Verify

- OTLP ingest open on `${OTLP_GRPC_PORT}` / `${OTLP_HTTP_PORT}`
- `docker logs global-gateway` shows accepted data from `ingest.layer=region-gateway`
