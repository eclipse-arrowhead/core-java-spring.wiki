## Service Overview

### Service Definition
**`service-register`**

### Service Access Control
Available for anyone within the local cloud, but a in case of secure mode service provider is allowed to register only its own services. It means that provider system name and system part of certificate common name must match for successful registration.

_Exception:_ Translator Supporting Core Sytem is allowed to register other services too.

### Service Description
Registers a service provided by a system.

_Related `application.properties` configurations:_
* [ttl_scheduled](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#ttl_scheduled)
* [ttl_interval](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#ttl_interval)
* [use_strict_service_intf_name_verifier](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_strict_service_intf_name_verifier)
* [use_strict_service_definition_verifier](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_strict_service_definition_verifier)
* [use_network_address_detector](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_network_address_detector)
* [filter_proxy_addresses](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#filter_proxy_addresses)
* [allow_self_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_self_addressing)
* [allow_non_routable_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_non_routable_addressing)

## Service Intrefaces

### HTTP interface

`POST /serviceregistry/register`

_**input**_: json

```json
{
  "serviceDefinition": "string",
  "providerSystem": {
    "systemName": "string",
    "address": "string",
    "port": 0,
    "authenticationInfo": "string",
    "metadata": {
      "additionalProp1": "string",
      "additionalProp2": "string",
      "additionalProp3": "string"
    }
  },
  "serviceUri": "string",
  "endOfValidity": "string",
  "secure": "string",
  "metadata": {
    "additionalProp1": "string",
    "additionalProp2": "string",
    "additionalProp3": "string"
  },
  "version": 0,
  "interfaces": [
    "string"
  ]
}
```

| Field | Type | Mandatory| Description |
| ----- | ---- | -------- | ----------- |
| serviceDefinition | string | yes | Name of the service definition. |
| providerSystem | object | yes | Represents the system which provides the service. |
| providerSystem.systemName | string| yes | Name of the provider system. |
| providerSystem.address| string | yes | Network address of the provider system. |
| providerSystem.port | string | yes | Port of the provider system. |
| providerSystem.authenticationInfo | string | no | Public key of the provider system's certificate. |
| providerSystem.metadata| key-value pairs | no | Additional properties about the provider system. |
| serviceUri | string | yes | URI of the service |
| endOfValidity| string | no | Service is available until this UTC timestamp (ISO8601 format). Example: 2011-12-03T10:15:30Z |
| secure | string | no| Security level of the service. Possible values: NOT_SECURE, CERTIFICATE, TOKEN |
| metadata| key-value pairs | no | Additional properties about the provided service instance. |
| version| integer | no | Version of the provided service instance |
| interfaces | string array | yes | List of the interfaces the service instance supports. Name pattern: protocol-SECURE|INSECURE-format. (e.g.: HTTP-SECURE-JSON) |



_**output**_:

Successful registration: `HTTP 201-Created`, json response:
```json
{
  "id": 0,
  "serviceDefinition": {
    "id": 0,
    "serviceDefinition": "string",
    "createdAt": "string",    
    "updatedAt": "string"
  },
  "provider": {
    "id": 0,
    "systemName": "string",
    "address": "string",
    "port": 0,
    "authenticationInfo": "string",
    "metadata": {
      "additionalProp1": "string",
      "additionalProp2": "string",
      "additionalProp3": "string"
    },
    "createdAt": "string",
    "updatedAt": "string"
  },
  "serviceUri": "string",
  "endOfValidity": "string",
  "secure": "string",
  "metadata": {
    "additionalProp1": "string",
    "additionalProp2": "string",
    "additionalProp3": "string"
  },
  "version": 0,
  "interfaces": [
    "string"
  ],
  "createdAt": "string",
  "updatedAt": "string"
}
```

Unsuccessful registration: `HTTP 400-Bad Request`

Authorization issue: `HTTP 401-Unauthorized`

Unexpected error: `HTTP 500-Internal Server Error`

## Service Changelog

| Release | Change |
| ------- | ------ |
| 4.2.0 | HTTP interface has been implemented |
| 4.4.0 | HTTP input: "metadata" optional field has been added to "providerSystem".
| 4.4.0 | HTTP output: "metadata" optional field has been added to "provider" |
| 4.4.0 | Service Access Control: Translator Core System has been added as exception, therefroe it is allowed to register services other than its own ones. |
| 4.4.0 | HTTP input: format of "endOfValidity" optional field has been changed to ISO8601.
| 4.4.0 | HTTP output: format of "endOfValidity" optional field has been changed to ISO8601.