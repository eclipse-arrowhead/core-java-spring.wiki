## Services produced

| service | scope | published |
| ----- | ----------- | ------ |
| [echo](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gatekeeper-echo) | Application + Core Systems | no |
| [global-service-discovery](https://github.com/eclipse-arrowhead/core-java-spring/wiki/global%E2%80%90service%E2%80%90discovery) | Orchestrator Core System | yes |
| [global-service-discovery-poll](https://github.com/eclipse-arrowhead/core-java-spring/wiki/global%E2%80%90service%E2%80%90discovery%E2%80%90poll) | Gatekeeper Core System | no |
| [multi-global-service-discovery](https://github.com/eclipse-arrowhead/core-java-spring/wiki/multi%E2%80%90global%E2%80%90service%E2%80%90discovery) | Choreographer Core System | yes |
| [multi-global-service-discovery-poll](https://github.com/eclipse-arrowhead/core-java-spring/wiki/multi%E2%80%90global%E2%80%90service%E2%80%90discovery%E2%80%90poll) | Gatekeeper Core System | no|
| [inter-cloud-negotiations](https://github.com/eclipse-arrowhead/core-java-spring/wiki/inter%E2%80%90cloud%E2%80%90negotiations) | Orchestrator Core System | yes |
| [inter-cloud-proposal](https://github.com/eclipse-arrowhead/core-java-spring/wiki/inter%E2%80%90cloud%E2%80%90proposal) | Gatekeeper Core System | no |
| [pull-clouds](https://github.com/eclipse-arrowhead/core-java-spring/wiki/pull%E2%80%90clouds) | QoS-monitor Core System | yes |
| [collect-system-addresses](https://github.com/eclipse-arrowhead/core-java-spring/wiki/collect%E2%80%90system%E2%80%90addresses) | QoS-monitor Core System | yes |
| [system-address-list](https://github.com/eclipse-arrowhead/core-java-spring/wiki/system%E2%80%90addresses%E2%80%90list) | Gatekeeper Core System | no |
| [collect-access-types](https://github.com/eclipse-arrowhead/core-java-spring/wiki/collect%E2%80%90access%E2%80%90types) | QoS-monitor Core System | yes |
| [access-type](https://github.com/eclipse-arrowhead/core-java-spring/wiki/access%E2%80%90type) | Gatekeeper Core System | no |
| [gatekeeper-relay-test](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gatekeeper%E2%80%90relay%E2%80%90test) | QoS-monitor Core System | yes |
| [join-relay-test](https://github.com/eclipse-arrowhead/core-java-spring/wiki/join%E2%80%90relay%E2%80%90test) | Gatekeeper Core System | no |
| [gatekeeper-get-cloud](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gatekeeper%E2%80%90get%E2%80%90cloud) | Orchestrator & QoS-monitor Core System | yes |

## Services consumed

| service | system | interface|
| ----- | ----------- | ------ |
| [query](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query) | Service Registry | HTTP/TLS/JSON |
| [query-multi](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query-multi) | Service Registry | HTTP/TLS/JSON |
| [query-all](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query-all) | Service Registry | HTTP/TLS/JSON |
| [authorization-control-inter](https://github.com/eclipse-arrowhead/core-java-spring/wiki/authorization%E2%80%90control%E2%80%90inter) | Authorization | HTTP/TLS/JSON |
| [orchestration-service](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90service) | Orchestrator | HTTP/TLS/JSON |
| [orchestration-qos-enabled](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90enabled) | Orchestrator | HTTP/TLS/JSON |
| [orchestration-qos-reservations](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90reservations) | Orchestrator | HTTP/TLS/JSON |
| [orchestration-qos-temporary-lock](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90temporary%E2%80%90lock) | Orchestrator | HTTP/TLS/JSON |
| [orchestration-qos-confirm-reservation](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90qos%E2%80%90confirm%E2%80%90reservation) | Orchestrator | HTTP/TLS/JSON |
| [global-service-discovery-poll](https://github.com/eclipse-arrowhead/core-java-spring/wiki/global%E2%80%90service%E2%80%90discovery%E2%80%90poll) | Gatekeeper | AMQP/TLS/JSON |
| [multi-global-service-discovery-poll](https://github.com/eclipse-arrowhead/core-java-spring/wiki/multi%E2%80%90global%E2%80%90service%E2%80%90discovery%E2%80%90poll) | Gatekeeper | AMQP/TLS/JSON |
| [inter-cloud-proposal](https://github.com/eclipse-arrowhead/core-java-spring/wiki/inter%E2%80%90cloud%E2%80%90proposal) | Gatekeeper | AMQP/TLS/JSON |
| [system-address-list](https://github.com/eclipse-arrowhead/core-java-spring/wiki/system%E2%80%90addresses%E2%80%90list) | Gatekeeper | AMQP/TLS/JSON |
| [access-type](https://github.com/eclipse-arrowhead/core-java-spring/wiki/access%E2%80%90type) | Gatekeeper | AMQP/TLS/JSON |
| [join-relay-test](https://github.com/eclipse-arrowhead/core-java-spring/wiki/join%E2%80%90relay%E2%80%90test) | Gatekeeper | AMQP/TLS/JSON |
| [gw-public-key](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gw%E2%80%90public%E2%80%90key) | Gateway | HTTP/TLS/JSON |
| [gw-connect-provider](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gw%E2%80%90connect%E2%80%90provider) | Gateway | HTTP/TLS/JSON |
| [gw-connect-consumer](https://github.com/eclipse-arrowhead/core-java-spring/wiki/gw%E2%80%90connect%E2%80%90consumer)| Gateway | HTTP/TLS/JSON |
| qos-monitor-public-key| QoS-Monitor| HTTP/TLS/JSON |
| qos-monitor-inter-relay-echo-measurement| QoS-Monitor| HTTP/TLS/JSON |
| qos-monitor-join-relay-test| QoS-Monitor| HTTP/TLS/JSON |
| qos-monitor-intra-ping-measurement| QoS-Monitor| HTTP/TLS/JSON |