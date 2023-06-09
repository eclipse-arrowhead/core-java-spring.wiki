# What makes my application system Arrowhead compliant?

1) There are a few Arrowhead Core System Service what your application system should be able to consume.
2) Your application must be identifiable in a proper way.

## Core System Services

### [Service Registry Core System](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Overview)

[**service-register**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/service%E2%80%90register) and [**service-unregister**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/service-unregister)<br />
Register/Unregister your service and system information into the Local Cloud. Use this at your application start up if your application provides a service.

[**register-system**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/register-system) and [**unregister-system**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/unregister-system) <br />
Register/Unregister only your system information into the Local Cloud. Use this at your application start up if your application only will consume services.

[**query**](https://github.com/eclipse-arrowhead/core-java-spring/wiki/query)<br />
You can look for other public core services by consuming this service. Use this for example to get the service details of **orchestration** service,

## Identification