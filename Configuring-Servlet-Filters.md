# Configuring Filters

In order to automagically add a Filter to your Microservice, implement the interface FilterConfiguration on a Spring bean. If the bean implementing ServeltConfiguration is also the type of Filter  being configured, only the method getMapping() need be implemented. This will be the context URL of your Filter.

```java
    public String[] getMapping();
```
The following default methods are provided that can be overrided if needed
```java
	default Class<? extends Filter> getFilter()
```
Default behaviour is use the class defining the configuration as the Filter
```java
	default String getName()


	default Map<String,String> getInitParameters()
```