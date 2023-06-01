## Build your own docker images
### Create arrowhed images
**Database image**

Go to the project root folder and execute:

`docker build -t ah-database -f docker/docker-arrowhead-database .`

Once it is done you will have an arrowhead database installed on Ubuntu 20.04 docker image.

_To customize the mysql-server installation you may edit the /docker/docker-arrowhead-database file._

### Initiate docker containers from the images
**Database instance**

Create and run a container with the command:

`docker run -d -p 3306:3306 ah-database`

**Core System instance**

`docker run -d --mount type=bind,source=<your-absolute-path>/application.properties,target=/otp/arrowhead-<coresystem-name>/application.properties,readonly ah-<corsystem-name>` 