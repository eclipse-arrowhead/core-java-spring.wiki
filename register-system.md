## Service Overview

### Service Definition
**`register-system`**

### Service Description
Registers the system into the Local Cloud.

* SD v4.2.x RELEASE (not available)
* SD v4.3.x RELEASE (not available)
* [SD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.4.0/register-system_sd.pdf) (ongoing)

_Related `application.properties` configurations:_
* [use_network_address_detector](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#use_network_address_detector)
* [filter_proxy_addresses](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#filter_proxy_addresses)
* [allow_self_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_self_addressing)
* [allow_non_routable_addressing](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#allow_non_routable_addressing)

## Interface Design Description

#### HTTP/TLS/JSON
* IDD v4.2.x RELEASE (not available)
* IDD v4.3.x RELEASE (not available)
* [IDD v4.4.x RELEASE](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.4.0/register-system_idd.pdf) (ongoing)

## Service Changelog

| Release | Change |
| ------- | ------ |
| 4.2.0 | HTTP interface has been implemented |
| 4.4.0 | HTTP input: "metadata" optional field has been added. |