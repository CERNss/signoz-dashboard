# Deployment Order

Follow this startup order to avoid broken forwarding paths.

## 第一阶段 (Phase 1)

1. 启动 `CN/signoz`
2. 启动 `OS/signoz`
3. 启动 `global/signoz`

## 第二阶段 (Phase 2)

1. 启动 `CN/region-gateway`
2. 启动 `OS/region-gateway`
3. 启动 `global/global-gateway`

## 第三阶段 (Phase 3)

1. 启动 `CN/node-collector`
2. 启动 `OS/node-collector`

## 第四阶段 (Phase 4)

1. 接入应用到 CN/OS 的 `node-collector` OTLP 入口

## Quick Verification After Each Phase

- Phase 1: three SigNoz UIs are reachable
- Phase 2: region/global gateway OTLP ports are reachable
- Phase 3: node collector OTLP ports are reachable
- Phase 4: local region sees full data; global sees sampled/whitelisted view
