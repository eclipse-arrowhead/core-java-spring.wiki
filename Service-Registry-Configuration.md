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
IP address of the server.

### `server.port`
Port number of the server.

### `domain.name`
Set this when the system is available via domain name within the network.

### `domain.port`
Set this when the system is available via domain port within the network.

### `core_system_name`
Name of the system. Must be always ’SERVICEREGISTRY’.

### `log_all_request_and_response`
Set to ’true’ in order to show all request/response in debug log.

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
Set to ’false’ in order to disable https mode.

### `server.ssl.key-store-type`
Type of the key store.

### `server.ssl.key-store`
Path to the key store.

### `server.ssl.key-store-password`
Password to the key store.

### `server.ssl.key-alias`
Alias name of the certificate.

### `server.ssl.key-password`
Password to the certificate.

### `server.ssl.client-auth`
Must be always ’need’ which means that SSL client authentication is necessary when SSL is enabled..

### `server.ssl.trust-store-type`
Type of the trust store.

### `server.ssl.trust-store`
Path to trust store.

### `server.ssl.trust-store-password`
Password to trust store.

### `disable.hostname.verifier`
If true, http client does not check whether the hostname is match one of the server’s SAN in its certificate.

## Logging Configuration
todo

`-Dlog4j.configurationFile={external-file}`