## Build your own docker images
**Database image**

Go to the project root folder and execute:

`docker build -t ah-database -f docker/docker-arrowhead-database .`

Once it is done you will have an arrowhead database installed on Ubuntu 20.04 docker image.

_To customize the mysql-server installation you may edit the /docker/docker-arrowhead-database file._

## Initiate docker containers from the images
**Database instance**

Create a container (a database instance) from the database image with the command:

`docker create -p <host-port>:3306 --name <your-container-name> ah-database`

_**-p:**_ Binds a port on the host machine to a container port in order to being accessable from outside of the container.<br />
_**--name:**_ Gives a human readable name to the container. For _example: arrowhead-database-mycloud1_.

This way you can create as much runnable database containers for as much different arrowhead cloud instances as it is necessary.

**Core System instance**

`docker run -d --mount type=bind,source=<your-absolute-path>/application.properties,target=/otp/arrowhead-<coresystem-name>/application.properties,readonly ah-<corsystem-name>` 