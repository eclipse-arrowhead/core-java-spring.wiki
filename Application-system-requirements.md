# What makes my application system Arrowhead compliant?

1) There are a few Arrowhead Core System Service what your application system should be able to consume.
2) Your application must be identifiable in a proper way.

## 1) Core System Services

### [Service Registry Core System](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Overview)

[**service-register**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/service%E2%80%90register) and [**service-unregister**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/service-unregister)<br />
Register/Unregister your service and system information into the Local Cloud. Use this at your application start up if your application provides a service.

[**register-system**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/register-system) and [**unregister-system**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/unregister-system) <br />
Register/Unregister only your system information into the Local Cloud. Use this at your application start up if your application only will consume services.

[**query**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query)<br />
Your application can look for other public core services by consuming this service. Use this for example to get the service details of **orchestration-service** at your application start-up.

### [Orchestrator Core System](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Orchestrator-Overview)

[**orchestration-service**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/orchestration%E2%80%90service)<br />
Finds a proper provider for your application's service request at runtime.

### [Authorization Core System](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Authorization-Overview)

[**auth-public-key**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/auth%E2%80%90public%E2%80%90key)<br />
Provides the public key of the Authorization Core System. Use this when your service provider application requires token level security.

## 2) Identification

In case of **secured** Local Clouds your application must be authenticatable by providing it's [Arrowhead compliant X.509 Certificate](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Certificate-Overview).