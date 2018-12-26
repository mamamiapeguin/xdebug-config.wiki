# laradock配置
## .env
WORKSPACE_INSTALL_XDEBUG=true  
PHP_FPM_INSTALL_XDEBUG=true
## php-fpm/xdebug.ini && workspace/xdebug.ini
```
xdebug.remote_host=host.docker.internal //具体以https://docs.docker.com/docker-for-mac/networking/#use-cases-and-workarounds I WANT TO CONNECT FROM A CONTAINER TO A SERVICE ON THE HOST根据docker版本查看对应的DNS
xdebug.remote_connect_back=0
xdebug.remote_port=9001 //避开9000，通常已被php-fpm container占用
xdebug.idekey=PHPSTORM

xdebug.remote_autostart=1
xdebug.remote_enable=1
xdebug.cli_color=1
xdebug.profiler_enable=0
xdebug.profiler_output_dir="~/xdebug/phpstorm/tmp/profiling"

xdebug.remote_handler=dbgp
xdebug.remote_mode=req

xdebug.var_display_max_children=-1
xdebug.var_display_max_data=-1
xdebug.var_display_max_depth=-1
```
## rebuild
docker-compose build php-fpm workspace  
docker-compose down && docker-compose up -d nginx mysql

# PHPSTORM配置
## Preferences > Language & Frameworks > PHP  
### Debug > Xdebug
**Debug port: 9001** //同xdebug.ini配置;  
[√] Can accept external connections //浏览器可以不用打开调试插件, 如chrome xdebug helper, Postman也能触发;  
### Servers
Name: laradock //同laradock .env文件中 PHP_IDE_CONFIG=serverName=laradock配置项  
Host: 10.0.75.1 //同laradock .env文件中 DOCKER_HOST_IP=10.0.75.1  
Mappings: <absolute_project_root> ~ /var/www/<project_name>  
**Servers配置不影响Xdebug触发，但会跳转不到对应的代码位置**

### 其他保持默认配置即可， 打开Start Listening fro PHP Debug Connections, 设置断点，开始调试吧