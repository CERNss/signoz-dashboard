# Global SigNoz Stack

## Role

- Independent Global SigNoz stack for CN/OS aggregated observability view
- Data source is only `global/global-gateway`
- Intended to hold metrics + sampled traces + whitelisted logs

## Start

```bash
cp ../.env.example ../.env
docker compose up -d
```

## Exposed Ports

- UI/API: `${SIGNOZ_UI_PORT}` -> container `8080`
- OTLP gRPC ingest: `${SIGNOZ_OTLP_GRPC_PORT}` -> container `4317`
- OTLP HTTP ingest: `${SIGNOZ_OTLP_HTTP_PORT}` -> container `4318`

## Verify

- Open SigNoz UI on `http://<GLOBAL_VM_IP>:${SIGNOZ_UI_PORT}`
- Ensure global gateway exporter points to `LOCAL_SIGNOZ_OTLP_ENDPOINT`
- Check logs:
  - `docker logs global-signoz`
  - `docker logs global-signoz-otel-collector`
