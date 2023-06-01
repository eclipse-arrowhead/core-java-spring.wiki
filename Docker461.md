## Build your own docker images
### Create arrowhed images
**Database image**
   * Go to the project root folder and execute: `docker build -t ah-database -f docker/docker-arrowhead-database .` Once it is done you will have an arrowhead database installed on Ubuntu 20.04 docker image.
### Initiate docker containers from the images
**Database instance**
   * Create and run a container with the command: `docker run -d -p 3306:3306 ah-database`