The system configuration properties can be found in the `application.properties` file located at `{core-system}/src/main/resources` folder.

_Note:_ During the build process this file is going to be built into the executable jar, but also going to be copied next to the jar file. Any modification in the configuration file located next to the executable jar file will overide the built in configuration property value.

For the detailed configuration descriptions please consult the [System Design Desription](https://github.com/arrowhead-f/core-java-spring/blob/aitia-docs/serviceregistry/docs/v4.6.0/serviceregistry_sysdd.pdf) document.