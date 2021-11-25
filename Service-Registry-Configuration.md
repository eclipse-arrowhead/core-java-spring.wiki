## System Configuration

The system configuration properties can be found in the `application.properties` file located at `{core-system}/src/main/resources` folder.

_Note:_ During the build process this file is going to be built into the executable jar, but also going to be copied next to the jar file. Any modification in the configuration file located next to the executable jar file will overide the built in configuration property value.

### `spring.datasource.url`
URL to the database.

### `spring.datasource.username`
Username to the database.

### `spring.datasource.password`
Password to the database.

### `spring.datasource.driver-class-name`
The driver provides the connection to the database and implements the protocol for transferring the query and result between client and database.

### `spring.jpa.database-platform`
Specify the database dialect for Java Persistence API.

### `spring.jpa.show-sql`
Set to true in order to log out the mysql queries. 

### `spring.jpa.properties.hibernate.format_sql`
Set to true to log out mysql queries in pretty format. (Effective only when _'spring.jpa.show-sql'_ is _'true'_)

### `spring.jpa.hibernate.ddl-auto`
Auto initialization of database tables. Value must be always _'none'_.

### `server.address`
todo

### `server.port`
todo

### `domain.name`
todo

### `domain.port`
todo

### `core_system_name`
todo

### `log_all_request_and_response`
todo

### `ping_scheduled`
todo

### `ping_timeout`
todo

### `ping_interval`
todo

### `ttl_scheduled`
todo

### `ttl_interval`
todo

### `use_strict_service_intf_name_verifier`
todo

### `use_strict_service_definition_verifier`
todo

### `use_network_address_detector`
todo

### `filter_proxy_addresses`
todo

### `allow_self_addressing`
todo

### `allow_non_routable_addressing`
todo

### `server.ssl.enabled`
todo

### `server.ssl.key-store-type`
todo

### `server.ssl.key-store`
todo

### `server.ssl.key-store-password`
todo

### `server.ssl.key-alias`
todo

### `server.ssl.key-password`
todo

### `server.ssl.client-auth`
todo

### `server.ssl.trust-store-type`
todo

### `server.ssl.trust-store`
todo

### `server.ssl.trust-store-password`
todo

### `disable.hostname.verifier`
todo

## Logging Configuration
todo

`-Dlog4j.configurationFile={external-file}`