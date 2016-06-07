When we [Remote Deploy](https://confluence.jetbrains.com/display/PhpStorm/Deploying+PHP+applications+with+PhpStorm) an application, we need the following steps to have Xdebug work:  
1. [Install Xdebug](https://programming-review.com/installing-xdebug-on-centos/) on the remote server  
2. Add [Browser Extension](https://confluence.jetbrains.com/display/PhpStorm/Browser+Debugging+Extensions)  
3. Configure [PhpStorm Preference](https://www.jetbrains.com/help/phpstorm/2016.1/configuring-xdebug.html)  
4. Set up [SSH Tunnel](https://confluence.jetbrains.com/display/PhpStorm/Remote+debugging+in+PhpStorm+via+SSH+tunnel)  

Supposed we have a remote deployment as 

Then we should add a remote PHP interpreter

When we passed the debugger validation

Set up a SSH Tunnel in terminal  
```
ssh -R 9000:localhost:9000 username_goes_here@hostname_goes_here
```

Turn on the Xdebug Helper in browser & Add breakpoint & Start Listening for PHP Debug Connections, then we can debug now.