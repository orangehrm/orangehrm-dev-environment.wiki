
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