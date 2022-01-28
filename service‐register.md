## Service Overview

### Service Definition
**`service-register`**

### Service Access Control
Available for anyone within the local cloud, but in case of secure mode service provider is allowed to register only its own services. It means that provider system name and system part of certificate common name must match for successful registration.

_Exception:_ Translator Supporting Core Sytem is allowed to register other services too.

### Service Description
Registers a service provided by a system.

* SD v4.2.x RELEASE (not available)
* SD v4.3.x RELEASE (not available)
* [SD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/sr-documentation/serviceregistry/docs/v4.4.0/service-register_sd.pdf) (ongoing)

_Related `application.properties` configurations:_
* [ttl_scheduled](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#ttl_scheduled)
* [ttl_interval](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#ttl_interval)
* [use_strict_service_intf_name_verifier](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_strict_service_intf_name_verifier)
* [use_strict_service_definition_verifier](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_strict_service_definition_verifier)
* [use_network_address_detector](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_network_address_detector)
* [filter_proxy_addresses](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#filter_proxy_addresses)
* [allow_self_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_self_addressing)
* [allow_non_routable_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_non_routable_addressing)

## Interface Design Description

#### HTTP/TLS/JSON
* IDD v4.2.x RELEASE (not available)
* IDD v4.3.x RELEASE (not available)
* [IDD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/sr-documentation/serviceregistry/docs/v4.4.0/service-register_idd.pdf) (ongoing)

## Service Changelog

| Release | Change |
| ------- | ------ |
| 4.2.0 | HTTP interface has been implemented |
| 4.4.0 | HTTP input: "metadata" optional field has been added to "providerSystem".
| 4.4.0 | HTTP output: "metadata" optional field has been added to "provider" |
| 4.4.0 | Service Access Control: Translator Core System has been added as exception, therefroe it is allowed to register services other than its own ones. |
| 4.4.0 | HTTP input: format of "endOfValidity" optional field has been changed to ISO8601.
| 4.4.0 | HTTP output: format of "endOfValidity" optional field has been changed to ISO8601.