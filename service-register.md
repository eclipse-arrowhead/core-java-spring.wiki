## Service Overview

### Service Definition
**`service-register`**

### Service Acces Control
Available for anyone within the local cloud, but a service provider is allowed to register only its own services. It means that provider system name and certificate common name must match for successful registration.

_Exception:_ Translator Supporting Core Sytem is allowed to register other services too.

### Service Description
Registers a service provided by a system.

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
| 4.4.0 | HTTP input: "metadata" optional fielad has been added to "providerSystem".
| 4.4.0 | HTTP output: "metadata" optional fielad has been added to "provider" |
| 4.4.0 | Service Acces Control: Translator Core System has been added as exception, therefroe it is allowed to register services other than its own ones. |