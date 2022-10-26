## Service Overview

### Service Definition
**`service-register`**

### Service Description
Registers the services provided by a system.

* SD v4.2.x RELEASE (not available)
* SD v4.3.x RELEASE (not available)
* [SD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.4.0/service-register_sd.pdf)
* [SD v4.5.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.5.0/service-register_sd.pdf)
* [SD v4.6.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.6.0/service-register_sd.pdf)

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
* [IDD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.4.0/service-register_idd.pdf)
* [IDD v4.5.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.4.0/service-register_idd.pdf)
* [IDD v4.6.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.6.0/service-register_idd.pdf)

## Service Changelog

| Release | Change |
| ------- | ------ |
| 4.2.0 | HTTP interface has been implemented |
| 4.4.0 | HTTP input: "metadata" optional field has been added to "providerSystem".
| 4.4.0 | HTTP output: "metadata" optional field has been added to "provider" |
| 4.4.0 | Service Access Control: Translator Core System has been added as exception, therefroe it is allowed to register services other than its own ones. |
| 4.4.0 | HTTP input: format of "endOfValidity" optional field has been changed to ISO8601.
| 4.4.0 | HTTP output: format of "endOfValidity" optional field has been changed to ISO8601.