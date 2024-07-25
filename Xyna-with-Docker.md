## Requirements
- docker
- docker-compose
- vi/vim/nano/any text editor

# Get your Docker Container Running

You can find our Docker Images [here](https://hub.docker.com/orgs/xynafactory/repositories) &nbsp; &nbsp;

The easiest way to get your first factory running is via docker-compose.yml file.
Pull one of the compose files from https://github.com/Xyna-Factory/xyna-images/tree/docker-compose/dockerHub . 

When using the docker-compose.yml, change the username to your preferred username, the userpassword to your preferred password and the userrole to ADMIN or MODELLER or use the example file with user XYNA password XYNAPW and userrole ADMIN.

After you've done that you'll need to execute 

``docker-compose up -d`` (to stop, use  ``docker-compose stop`` )

wait until it's finished loading the images from docker Hub and afterwards you will need to enter the modeller container.
With ``docker ps`` you can get your Container name it should be similar to xyna-images-modeller-1 and execute

You can easily add your first user by entering the container:
`` docker exec -it $yourDirectory-xyna-1 bash ``
and using the creatuser command like 
`` ./xynafactory.sh createuser -domainName XYNA -password $USERPASSWORD -roleName ADMIN -userName $USERNAME ``


Now you can go to http://localhost:8000/modeller/ and start working with your own local Xyna-Factory.


# Get the Applications

With ``docker ps`` you can get your Container name it should be similar to xyna-images-xyna-1
With ``docker cp $yourDirectory-xyna-1:/tmp/XynaFactoryBundle/XynaFactory_v10.0.0.1_20240703_1204.zip .  `` you can get our application files. Unzip and use ``find . -name "*.app"`` to locate the applications.
In the "Factory Manager" you can click "Import Application" to add the applications you want to use.
![grafik](https://github.com/Xyna-Factory/xyna/assets/155728902/8df53f24-7138-49a5-baa1-e3a4b619e649)
