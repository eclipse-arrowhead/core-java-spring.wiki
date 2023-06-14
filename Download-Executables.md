### Requirements

* Make sure you have the proper version of **Java** installed.
* Make sure you have the proper version of **MySQL** installed.

See details [here](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Implementation#technology-stack).

>**Hint:** [MySQL connections configuration](https://github.com/eclipse-arrowhead/core-java-spring/wiki/MySQL-Connections)

### Download and prepare

* Go to [releases](https://github.com/eclipse-arrowhead/core-java-spring/releases) and download the `release-{version}.zip` file.
* Unzip the files.
* Go to the `scripts` folder and execute `mysql -u {username} -p <create_empty_arrowhead_db.sql` command in order to create the database.

### Start the core systems

* Make sure you have the proper values in the [configuration file](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Service-Registry-Configuration#system-configuration) before starting the required core systems. 
* Note that always the Service Registry Core System have to be started first. The other ones should be started only when Service Registry is up and running.

**Starting the core systems manually:**

Go to `core-system/target` folder and execute `java -jar arrowhead-{core-system}-{version}.jar`

> _**Hint:**_ [customize the memory usage](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Java-Memory-Usage)

**Starting the core system automatically:**

Go to the `scripts` folder and execute `start_core_systems.sh` or `start_core_systems.bat` depending on your operating system.

### What's next?
Make your application system [Arrowhead compliant](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Application-system-requirements) or [run some demo](https://github.com/arrowhead-f/sos-examples-spring/tree/master).