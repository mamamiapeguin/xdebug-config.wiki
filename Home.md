When we [Remote Deploy](https://confluence.jetbrains.com/display/PhpStorm/Deploying+PHP+applications+with+PhpStorm) an application, we need the following steps to have Xdebug work:  
1. [Install Xdebug](https://programming-review.com/installing-xdebug-on-centos/) on the remote server  
2. Add [Browser Extension](https://confluence.jetbrains.com/display/PhpStorm/Browser+Debugging+Extensions)  
3. Configure [PhpStorm Preference](https://www.jetbrains.com/help/phpstorm/2016.1/configuring-xdebug.html)  
4. Set up [SSH Tunnel](https://confluence.jetbrains.com/display/PhpStorm/Remote+debugging+in+PhpStorm+via+SSH+tunnel)  

Supposed we have a remote deployment as ![](https://raw.githubusercontent.com/mamamiapeguin/xdebug-config/master/remote%20deployment.png)

Then we should add a remote PHP interpreter![](https://raw.githubusercontent.com/mamamiapeguin/xdebug-config/master/remote%20interpreter.png)

When we passed the debugger validation![](https://raw.githubusercontent.com/mamamiapeguin/xdebug-config/master/validate%20debugger%20configuration%20on%20web%20server.png)

Set up a SSH Tunnel in terminal  
```
ssh -R 9000:localhost:9000 username_goes_here@hostname_goes_here
```

Turn on the Xdebug Helper in browser & Add breakpoint & Start Listening for PHP Debug Connections, then we can debug now.
![](https://raw.githubusercontent.com/mamamiapeguin/xdebug-config/master/xdebug%20profile.png)