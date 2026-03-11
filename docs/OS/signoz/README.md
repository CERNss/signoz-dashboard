# OS SigNoz Stack

## Role

- Independent OS-local SigNoz stack for full troubleshooting visibility
- Receives telemetry from `OS/region-gateway`
- Not shared with CN or Global storage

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

- Open SigNoz UI on `http://<OS_VM_IP>:${SIGNOZ_UI_PORT}`
- Ensure gateway exporter points to `LOCAL_SIGNOZ_OTLP_ENDPOINT`
- Check logs:
  - `docker logs os-signoz`
  - `docker logs os-signoz-otel-collector`
