In order to compile only one specified module (Core System) use the following maven command:

**`mvn -pl {module-name} -am -DskipTests clean install`**

It will compile first the modules which the required one is depending on (such as _core-common_) and the required module after.

_Example:_ `mvn -pl serviceregistry -am -DskipTests clean install`