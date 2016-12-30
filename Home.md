Welcome to the orangehrm-dev-environment wiki!
# What is orangehrm-dev-environment ?
Orangehrm-dev-environment is a development environment for [OrangeHRM](https://www.orangehrm.com/) that is created using docker. This environment use three containers from [orangehrm-dev-image](https://hub.docker.com/r/orangehrm/orangehrm-dev-image/), [mysql-5.5-image](https://hub.docker.com/_/mysql/) and [phpmyadmin-image](https://hub.docker.com/r/phpmyadmin/phpmyadmin/). More information about each container can be found in their official docker-hub repositories. Please read carefully [readme](https://github.com/orangehrm/orangehrm-dev-environment/blob/master/README.md) file provided for the repository.

# How to set up ?
1. download the [latest release](https://github.com/orangehrm/orangehrm-dev-environment/releases).
2. extract it anywhere you want. (make sure the [prerequisites](https://github.com/orangehrm/orangehrm-dev-environment/blob/master/README.md) are available in your host machine)
3. open terminal and go to the extracted directory.
4. disable ports 80 and 443 if they are used by your localhost (or follow the guide for _how to use both localhost and docker container ?_)
4. run the command `docker-compose up -d`
5. run `docker ps` and make sure `dev_web` , `dev_mysql` and `dev_phpmyadmin` containers are up and running.
6. access to phpmyadmin through browser (`localhost:9090`)

**Note** - For video tutorials on how to set up the dockerized development environment refer [this](https://www.youtube.com/watch?v=5CWRY0-KZb0&list=PLUISqLWW-TB746M49LMh2G1aO8AiCjEcW)
# How to install orangehrm eagle-core ?
1. get a checkout from `https://repos.orangehrm.com/enterprise/branch/eagle-core/` into the `ohrm_dev` directory
2. add a virtual host (follow the guide for _how to create virtual host ?_ ) for your directory
3. access from the browser (`https://vhost`)
4. continue the usual installation

# How to create virtual host ?
For the environment, virtual hosts are automated (only for orangehrm system instances).Automated virtual host will be your main directory name. To use automated virtual hosts follow the below steps.

1. your directory path should match to `/var/www/html/YOUR_DIR_NAME/symfony` in container. (here /var/www/html direcoty is ohrm_dev directory in host machine)
2. add the line `127.0.0.1 YOUR_DIR_NAME` to /etc/hosts in your host machine.
3. restart containers if needed (run `docker-compose restart`).
4. access from browser (`https://YOUR_DIR_NAME`)

# How to use both localhost and docker environment ?
In order to use localhost and docker container both at the same time you need to change the exposed ports of `dev_web` container. By default `dev_web` container exposes port 80 as 80 and port 443 as 443 to host machine.

As an example let's expose port 8080 instead of port 80 and expose port 7070 instead of port 443. To do this change the _ports:_ section under dev_web key in docker-compose.yml .

change 
```
ports:
      - "443:443"
      - "80:80"
```
to
```
ports:
      - "7070:443"
      - "8080:80"
```
Now access from browser by typing `https://vhost:7070`.

_**Note** -  please do not use the port 9090, since it is used by phpmyadmin container._

# How to change web root directory ?
Change the mounted volume path of web root to your own directory under dev_web -> volumes key in docker-compose.yml.

change
```
volumes:
      - ./ohrm_dev:/var/www/html
```
to
```
volumes:
      - YOUR_DIR_PATH:/var/www/html
```

# How to change configuration files ?
You can find all the configuration files in `/config` folder. Configuration files related to apache, mysql-client, mysql-server and php are available in there. If you want, you can change them and make sure to restart containers after the changes.

# How to view log files ?
Log files related to each containers and included software tools are located in `/logs` directory. Also you can view container log by running `docker logs <containerID>`.

# How to use xdebug with phpStorm
1. add following lines to your php.ini
 ```
 xdebug.remote_enable=1
 xdebug.idekey=PHPSTORM
 xdebug.remote_connect_back=1
 xdebug.remote_host= DOCKER_CONTAINER_IP
 ```
 **Note** - to get DOCKER_CONTAINER_IP run the command `sudo ip addr show docker0` in your host machine

2. Edit the debug configurations as usual in the phpstorm `Run -> Edit Configurations`