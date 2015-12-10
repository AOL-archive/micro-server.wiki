By default Microserver will capture Metrics using [Codahale Metrics](https://github.com/dropwizard/metrics), integrated with Spring via [Ryan Tenney's awesome Metrics-Spring library](https://github.com/ryantenney/metrics-spring). By default Metrics are available via JMX as MBeans, or are reported hourly to the console.

To change the default configuration initialisation Consumer on CodahaleMetricsConfigurer to one that configures Codahale Metrics in the desired way. Default configuration is 

```java
     (metricRegistry)-> {
		
		JmxReporter.forRegistry(metricRegistry) .build()
        .start();
		
		 ConsoleReporter
         .forRegistry(metricRegistry)
         .build()
         .start(1, TimeUnit.HOURS);
	};
```
To switch off Metrics reporting entirely call 
```java
      CodahaleMetricsConfigurer.switchOff()
```