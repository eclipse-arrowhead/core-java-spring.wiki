### Requirements

* Make sure you have the proper version of **Java** installed.
* Make sure you have the proper version of **Maven** installed.
* Make sure you have the proper version of **MySQL** installed.

See details [here](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Implementation#technology-stack).

>**Hint:** [MySQL connections configuration](https://github.com/eclipse-arrowhead/core-java-spring/wiki/MySQL-Connections)

### Compile the source code

* Download or clone the source code.
* Go to the `core-java-spring` root folder and execute `mvn install -DskipTests`.
  * By default the test certificates will be built into the executable jar files. If you want [your own certificates](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Certificate-Creation) being built-in, then create and place them into the proper folders `{core-system}/src/main/resources/certificates` before executing the above mentioned maven command.
* After the build is complete, the executable jars with the appropriate `application.properites` [configuration file](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#system-configuration) will be available in their directory: `{core-system}/target`.
* Go to the `scripts` folder and execute `mysql -u {username} -p <create_empty_arrowhead_db.sql` command in order to create the database.

> _**Hint:**_ [compile only one module](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Compile-Only-One-Module)

### Start the core systems

* Make sure you have the proper values in the [configuration file](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#system-configuration) before starting the required core systems. 
* Note that always the Service Registry Core System have to be started first. The other ones should be started only when Service Registry is up and running.

**Starting the core systems manually:**

Go to `core-system/target` folder and execute `java -jar arrowhead-{core-system}-{version}.jar`

> _**Hint:**_ [customize the memory usage](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Java-Memory-Usage)

**Starting the core system automatically:**

Go to the `scripts` folder and execute `start_core_systems.sh` or `start_core_systems.bat` depending on your operating system.

### Video tutorial
See our [video tutorial](https://www.youtube.com/watch?v=52Up5iDJKx4).

### What's next?
Make your application system [Arrowhead compliant](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Application-system-requirements) or [run some demo](https://github.com/arrowhead-f/sos-examples-spring/tree/master).
