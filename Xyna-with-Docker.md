## Requirements
- docker
- docker-compose
- vi/vim/nano/any text editor

# Get your Docker Container Running

You can find our Docker Images [here](https://hub.docker.com/orgs/xynafactory/repositories) &nbsp; &nbsp;

The easiest way to get your first factory running is via docker-compose.yml file.
Create a file named docker-compose.yml and enter the content below. It is not important where you create this file.

Please change the username (XYNA) to your prefered username, the userpassword (XYNA) to your prefered password and the userrole to ADMIN or MODELLER.

After you've done that you'll need to execute 

``docker-compose up -d`` (to stop, use  ``docker-compose stop``

wait till it's finished loading the images from dockerhub and afterwards you will need to enter the modeller container.
With ``docker ps`` you can get your Container name it should be similar to xyna-images-modeller-1 and execute

`` docker exec -it $yourDirectory-modeller-1 bash ``

`` apachectl start ``

Now you can go to http://localhost:8000/modeller/ and start working with your own local Xyna Factory.

The example user is XYNA and the password is XYNA
IMPORTANT: THIS IS AN EXAMPLE. PLEASE CHANGE THE USERNAME 'XYNA' AND THE PASSWORD 'XYNA' UNDER configs source/target/content
```
services:
   mariadb:
    image: mariadb:11.3
    restart: unless-stopped
    environment:
      - MYSQL_DATABASE=xyna
      - MYSQL_USER=xyna
      - MYSQL_ROOT_PASSWORD=db_root_pwd
      - MYSQL_PASSWORD=xyna_db_pwd
    expose:
      - 3306
    healthcheck:
      test: ["CMD-SHELL", "mariadb -u $$MYSQL_USER -p$$MYSQL_PASSWORD $$MYSQL_DATABASE -e 'select 1;'"]
      interval: 5s
      timeout: 3s
      retries: 6
      start_period: 5s

   xyna:
    image: xynafactory/factory:0.9.1
    environment:
     - DONT_USE_H2DB=true
     - DB_JDBC_URL=//mariadb:3306/xyna
     - DB_USER=xyna
     - DB_PASSWORD=xyna_db_pwd
     - USERARCHIVE_XMLFILEPATH=defaultHISTORY/userarchive.xml
     - USERARCHIVE_MOUNTDIRECTORY=/userarchive
    configs:
     - source: userarchive.XYNA.password
       target: /userarchive/XYNA.password
     - source: userarchive.XYNA.name
       target: /userarchive/XYNA.name
     - source: userarchive.XYNA.role
       target: /userarchive/XYNA.role
    expose:
      - 4245
    healthcheck:
      test: "echo -n $$'status\x1D\x1D\x04' | nc 127.0.0.1 4242 2>&1"
      interval: 1s
      timeout: 5s
      retries: 60
      start_period: 180s
    depends_on:
      mariadb:
        condition: service_healthy

   modeller:
    image: xynafactory/modeller:0.9
      #restart: unless-stopped
    entrypoint: ["tail", "-f", "/dev/null"] #apachectl start
      # command: ["apachectl", "start"]
    environment:
      - MODELLER_PORT=8000
      - MODELLER_HOSTNAME="xyna"
      - GUIHTTP_URL="http://xyna:4245"
      - GUIHTTP_COOKIE_FLAGS="off"
      - RESOLVER="127.0.0.11"
    ports:
      - 8000:8000
    depends_on:
      - xyna
configs:

 userarchive.XYNA.name:
   content: |
    XYNA
 userarchive.XYNA.password:
   content: |
    XYNA
 userarchive.XYNA.role:
   content: |
    ADMIN
```


# Get the Applications

With ``docker ps`` you can get your Container name it should be similar to xyna-images-xyna-1
With ``docker cp $yourDirectory-xyna-1:/tmp/XynaFactoryBundle/XynaFactory_v10.0.0.1_20240703_1204.zip .  `` you can get our application files. Unzip and use ``find . -name "*.app"`` to locate the applications.
In the "Factory Manager" you can click "Import Application" to add the applications you want to use.
![grafik](https://github.com/Xyna-Factory/xyna/assets/155728902/8df53f24-7138-49a5-baa1-e3a4b619e649)
