# 多区域 SigNoz + OpenTelemetry 概念验证（Docker Compose）

该项目是一个基于 3 台虚拟机的可观测性 PoC（概念验证），用于验证严格的分层架构与治理规范：

* 跨区域统一字段规范
* 应用流量必须先进入节点采集器（node collector）
* 每个区域拥有独立的网关（gateway）和 SigNoz 栈
* 区域网关同时写入本地 SigNoz 和全局网关（双写）
* 全局仅展示聚合指标、采样链路以及白名单日志

## 拓扑结构

必需的数据流：

`App -> node collector -> region gateway -> local SigNoz`

`region gateway -> global gateway -> global SigNoz`

架构和部署规范严格禁止：

`App -> gateway` 和 `App -> SigNoz`

详细文本拓扑说明见：`docs/topology.md`

## 目录结构

* `docs/`：架构与部署文档
* `builder/shared/`：共享环境模板和基础采集器模板
* `builder/CN/`：CN 区域部署单元（`node-collector`、`region-gateway`、`signoz`）
* `builder/OS/`：OS 区域部署单元（`node-collector`、`region-gateway`、`signoz`）
* `builder/global/`：全局部署单元（`global-gateway`、`signoz`）

## 虚拟机角色

* CN 虚拟机：运行 `builder/CN/signoz`、`builder/CN/region-gateway`、`builder/CN/node-collector`
* OS 虚拟机：运行 `builder/OS/signoz`、`builder/OS/region-gateway`、`builder/OS/node-collector`
* Global 虚拟机：运行 `builder/global/signoz`、`builder/global/global-gateway`

## 启动顺序

必须严格按照 `docs/deployment-order.md`：

1. 启动所有三个 SigNoz 栈（CN、OS、Global）
2. 启动 CN/OS 区域网关和全局网关
3. 启动 CN/OS 节点采集器
4. 应用仅指向 CN/OS 的节点采集器

## 验证清单

1. SigNoz UI 可访问（默认：`CN:3301`、`OS:3302`、`Global:3303`）
2. CN/OS 节点采集器能接收来自应用的 OTLP 流量（`4317/4318`）
3. CN/OS 区域网关能接收来自节点采集器的数据（`5317/5318`）
4. CN/OS 本地 SigNoz 展示完整的排障数据
5. Global SigNoz 仅展示：采样链路 + 全量指标 + 白名单日志
6. 敏感日志字段在进入 Global 前已脱敏或移除

## 常见问题排查

* 端点配置不一致：检查 `.env` 中的
  `REGION_GATEWAY_OTLP_ENDPOINT`、`GLOBAL_GATEWAY_OTLP_ENDPOINT`、`LOCAL_SIGNOZ_OTLP_ENDPOINT`
* 跨虚拟机网络：确保防火墙/安全组开放必要端口
* Global 无数据：检查 gateway 配置中的
  `ingest.layer=region-gateway` 和 `log.allow_global=true`
* 端口冲突：若多个服务在同一 VM，需使用不同宿主机端口
* Collector 启动失败：检查 `collector.yaml` 的 YAML 语法和环境变量展开

## 字段规范

必须使用标准化资源字段（详见 `docs/field-convention.md`），并在网关采集器配置中强制执行：

* `service.name`、`service.namespace`、`service.version`
* `deployment.environment`、`region`、`cluster`、`team`、`tenant`、`data.classification`
