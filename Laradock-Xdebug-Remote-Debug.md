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
## Preferences > Language & Frameworks > Debug > Xdebug
**Debug port: 9001** //同xdebug.ini配置;  
[√] Can accept external connections //浏览器可以不用打开调试插件, 如chrome xdebug helper, Postman也能触发;  
**其他不用做任何配置，保持默认即可，包括DBGP proxy, Servers, 全都不用额外配置**

### 打开Start Listening fro PHP Debug Connections, 设置断点，开始调试吧