As of v0.60 of Microserver, Microserver supports custom plugins or modules.

# Creating a custom Plugin

Plugins implement the [com.aol.micro.server.Plugin](http://static.javadoc.io/com.aol.microservices/micro-core/0.80/com/aol/micro/server/Plugin.html) interface. It allows 

* jax-rs configuration to be set (resources, packages etc)
* Spring configuration to be set (via Spring Configuration classes)
* Servlet related configuration (Servlets, Filters, Listeners etc)
* Webserver and jax-rs implementations to be configured
* Jackson properties and modules to be configured

Inside your plugin jar you should create the directory structure

META-INF/services/

Inside services add a file with the name 

com.aol.micro.server.Plugin

And inside this file, add the full path to your implementation of Plugin (you may add multiple per jar or project).

## Example Plugins

1. [micro-reactive](https://github.com/aol/micro-server/tree/master/micro-reactive)
2. [micro-events](https://github.com/aol/micro-server/tree/master/micro-events)
3. [micro-data](https://github.com/aol/micro-server/tree/master/micro-data)
4. [micro-metrics](https://github.com/aol/micro-server/tree/master/micro-metrics)
5. [micro-swagger](https://github.com/aol/micro-server/tree/master/micro-swagger)
6. [micro-client](https://github.com/aol/micro-server/tree/master/micro-client)
7. [micro-grizzly](https://github.com/aol/micro-server/tree/master/micro-grizzly)
8. [micro-jersey](https://github.com/aol/micro-server/tree/master/micro-jersey)
9. [micro-guava](https://github.com/aol/micro-server/tree/master/micro-guava)
10. [micro-ip-tracker](https://github.com/aol/micro-server/tree/master/micro-ip-tracker)
11. [micro-cors](https://github.com/aol/micro-server/tree/master/micro-cors)