As of v0.60 of Microserver, Microserver supports custom plugins or modules.

# Creating a custom Plugin

Plugins implement the com.aol.micro.server.FunctionalModule interface. It allows 

* jax-rs configuration to be set (resources, packages etc)
* Spring configuration to be set (via Spring Configuration classes)
* Servlet related configuration (Servlets, Filters, Listeners etc)

Inside your plugin jar you should create the directory structure

META-INF/services/

Inside services add a file with the name 

com.aol.micro.server.FunctionalModule

And inside this file, add the full path to your implementation of FunctionalModule (you may add multiple per jar or project).

## Example Plugins

1. [micro-data](https://github.com/aol/micro-server/tree/master/micro-data)
2. [micro-metrics](https://github.com/aol/micro-server/tree/master/micro-metrics)
3. [micro-swagger](https://github.com/aol/micro-server/tree/master/micro-swagger)