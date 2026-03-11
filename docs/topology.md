# Topology (Text Diagram)

```text
                          +--------------------------------------+
                          |             Global VM                |
                          |                                      |
                          |  +-------------------------------+   |
CN VM                     |  | global/global-gateway         |   |
+----------------------+  |  | OTLP in: 5317/5318           |   |
| CN/node-collector    |  |  +---------------+---------------+   |
| OTLP in: 4317/4318   |  |                  |                   |
| filelog/hostmetrics  |  |                  v                   |
+----------+-----------+  |     +---------------------------+    |
           |              |     | global/signoz             |    |
           v              |     | UI/API: 8080             |    |
+----------------------+  |     | OTLP in: 4319/4320       |    |
| CN/region-gateway    +--+---->| (Global aggregated view)  |    |
| OTLP in: 5317/5318   |  |     +---------------------------+    |
| enrich + sample      |  +--------------------------------------+
| redact + whitelist   |
+-----+-----------+----+
      |           |
      |           +-----> Global VM / global-gateway
      v
+----------------------+
| CN/signoz            |
| UI/API: 8080         |
| OTLP in: 4319/4320   |
| (full local details) |
+----------------------+


OS VM
+----------------------+        +----------------------+
| OS/node-collector    | -----> | OS/region-gateway    |
| OTLP in: 4317/4318   |        | OTLP in: 5317/5318   |
+----------------------+        +-----+-----------+----+
                                       |           |
                                       |           +-----> Global VM / global-gateway
                                       v
                             +----------------------+
                             | OS/signoz            |
                             | UI/API: 8080         |
                             | OTLP in: 4319/4320   |
                             | (full local details) |
                             +----------------------+
```

## Mandatory Traffic Boundaries

- Allowed: `App -> node-collector`
- Allowed: `node-collector -> region-gateway`
- Allowed: `region-gateway -> local signoz`
- Allowed: `region-gateway -> global-gateway -> global signoz`
- Forbidden: `App -> region-gateway`
- Forbidden: `App -> local/global signoz`
