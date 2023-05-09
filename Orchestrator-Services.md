## Services produced

| service | scope | published |
| ----- | ----------- | ------ |
| [echo](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orhestrator-echo) | Application + Core Systems | no |
| [orchestration-service](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90service) | Application + Core Systems | yes |
| [orchestration-service-by-proxy](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90service%E2%80%90by%E2%80%90proxy) | Workflow Choreographer Core System | yes |
| [orchestration-service-by-id](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90service%E2%80%90by%E2%80%90id) | Application + Core Systems | yes |
| [orchestration-create-flexible-store-rules](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90create%E2%80%90flexible%E2%80%90store%E2%80%90rules) | Plant Description Engine Core System | yes |
| [orchestration-remove-flexible-store-rule](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90remove%E2%80%90flexible%E2%80%90store%E2%80%90rule) | Plant Description Engine Core System | yes |
| [orchestration-clean-flexible-store](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90clean%E2%80%90flexible%E2%80%90store) | Plant Description Engine Core System | yes |
| [orchestration-qos-enabled](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90enabled) | Gatekeeper Core System | yes |
| [orchestration-qos-reservations](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90reservations) | Gatekeeper Core System | yes |
| [orchestration-qos-temporary-lock](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90temporary%E2%80%90lock) | Gatekeeper Core System | yes |
| [orchestration-qos-confirm-reservation](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90confirm%E2%80%90reservation) | Gatekeeper Core System | yes |

## Services consumed

| service | system | interface|
| ----- | ----------- | ------ |
| [query](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query) | Service Registry | HTTP/TLS/JSON |
| [query-multi](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query-multi) | Service Registry | HTTP/TLS/JSON |
| [query-by-system-id](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query-by-system-id) | Service Registry | HTTP/TLS/JSON |
| [query-by-system](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query-by-system) | Service Registry | HTTP/TLS/JSON |
| [token-generation](https://github.com/eclipse-arrowhead/core-java-spring/wiki/token%E2%80%90generation) | Authorization | HTTP/TLS/JSON |
| [authorization-control-intra](https://github.com/eclipse-arrowhead/core-java-spring/wiki/authorization%E2%80%90control%E2%80%90intra) | Authorization | HTTP/TLS/JSON |
| [global-service-discovery](https://github.com/eclipse-arrowhead/core-java-spring/wiki/global%E2%80%90service%E2%80%90discovery) | Gatekeeper | HTTP/TLS/JSON |
| [inter-cloud-negotiations](https://github.com/eclipse-arrowhead/core-java-spring/wiki/inter%E2%80%90cloud%E2%80%90negotiations) | Gatekeeper | HTTP/TLS/JSON |
| [gatekeeper-get-cloud](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gatekeeper%E2%80%90get%E2%80%90cloud) | Gatekeeper | HTTP/TLS/JSON |
| qos-monitor-intra-ping-measurement | QoS Monitor | HTTP/TLS/JSON |
| qos-monitor-intra-ping-median-measurement | QoS Monitor | HTTP/TLS/JSON |
| qos-monitor-inter-direct-ping-measurement | QoS Monitor | HTTP/TLS/JSON |
| qos-monitor-inter-relay-echo-measurement | QoS Monitor | HTTP/TLS/JSON |