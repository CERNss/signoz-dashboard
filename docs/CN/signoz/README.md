# CN SigNoz Stack

## Role

- Independent CN-local SigNoz stack for full troubleshooting visibility
- Receives telemetry from `CN/region-gateway`
- Not shared with OS or Global storage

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

- Open SigNoz UI on `http://<CN_VM_IP>:${SIGNOZ_UI_PORT}`
- Ensure gateway exporter points to `LOCAL_SIGNOZ_OTLP_ENDPOINT`
- Check logs:
  - `docker logs cn-signoz`
  - `docker logs cn-signoz-otel-collector`
