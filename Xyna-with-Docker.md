## Requirements
- docker
- docker-compose
- vi/vim/nano/any text editor

# Get your Docker Container Running

You can find our Docker Images [here](https://hub.docker.com/orgs/xynafactory/repositories) &nbsp; &nbsp;

The easiest way to get your first factory running is via `docker-compose.yml` file.
Pull one of the compose files from https://github.com/Xyna-Factory/xyna-images/tree/main/dockerHub . 

When using the docker-compose.yml, change the username to your preferred username, the userpassword to your preferred password and the userrole to ADMIN or MODELLER or use the example file with user XYNA password XYNAPW and userrole ADMIN.

After you've done that you'll need to execute 
```bash
docker-compose up -d
``` 
(To stop, use  `docker-compose stop`). Wait until it's finished loading the images from docker Hub and the containers are running. Use the command `docker ps` to get a list of the running containers. You should see three containers with names similar to:
```text
<docker-compose-dir>-xyna-1
<docker-compose-dir>-modeller-1
<docker-compose-dir>-mariadb-1
```

To add your first user, enter the xyna container:
```bash
docker exec -it <docker-compose-dir>-xyna-1 bash
```
and execute the `creatuser` command like 
```bash
./xynafactory.sh createuser -domainName XYNA -password $USERPASSWORD -roleName ADMIN -userName $USERNAME
```

Now you can open http://localhost:8000/modeller/ in your web browser and start working with your own local Xyna-Factory.

# Get Xyna applications

The official Xyna applications are included in the Xyna-Factory bundle, which is located in the directory `/tmp/XynaFactoryBundle` inside the xyna container. 
The file has the following format: `XynaFactory_<version>_<timestamp>.zip`.
Execute the command
```bash
docker cp <docker-compose-dir>-xyna-1:/tmp/XynaFactoryBundle/XynaFactory_<version>_<timestamp>.zip .  
```
to copy the bundle to your local machine. 
Unzip the archive and use ``find . -name "*.app"`` to locate the applications.
In the "Xyna Factory Manager" you can click "Import Application" to add the applications you want to use.

![grafik](https://github.com/Xyna-Factory/xyna/assets/155728902/8df53f24-7138-49a5-baa1-e3a4b619e649)

# Developing Xyna with containers

When using the containers for developing and testing Xyna, a few configuration changes in the `docker-compose.yml` are helpful.
By default, the xyna container stops when the Xyna-Factory shuts down.
To change this behavior set the option
```text
SYNC_CONTAINER_LIFECYCLE_TO_FACTORY=false
```
to false, to keep the container running independently of the Xyna-Factory process.
If you change this parameter before the container was initially created via `docker-compose`, you need to run the script `/k8s/xyna/factory.sh` manually once.

Next, we can expose an additional port, e.g. 4000 for remote debugging. Add the following line to the ports property of the xyna service:
```yaml
ports:
  - 4000:4000
```
The first number specifies the host port and the second number is the container port. To start the factory in debug mode, run
```bash
./xynafactory.sh -d 4000 start
```
with the correct container port. Then you can remote debug the Xyna-Factory inside the container by attaching to the host port with your IDE.