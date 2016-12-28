1. download the [latest release](https://github.com/orangehrm/orangehrm-dev-environment/releases).
2. extract it anywhere you want. (make sure the [prerequisites](https://github.com/orangehrm/orangehrm-dev-environment/blob/master/README.md) are available in your host machine)
3. open terminal and go to the extracted directory.
4. disable ports 80 and 443 if they are used by your localhost (or follow the guide for _how to use both localhost and docker container ?_)
4. run the command `docker-compose up -d`
5. run `docker ps` and make sure `dev_web` , `dev_mysql` and `dev_phpmyadmin` containers are up and running.
6. access to phpmyadmin through browser (`localhost:9090`)