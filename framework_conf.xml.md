# framework_conf.xml

The framework_conf.xml file is a usual XML file containing information that is needed during start up of core/lms.

A usual framework_conf.xml looks like this:

````xml
<framework>
  <executionManager>
    <maxThreadCount> 1 </maxThreadCount>
    <clock enabled="false" unit="ms">40</clock>
  </executionManager>
  <modulesToLoad logLevel="DEBUG">
    <module logLevel="DEBUG">camera_importer</module>
    <module>image_converter</module>
    <module>image_logger</module>
  </modulesToLoad>
</framework>
````

## \<executionManager\>
**\<maxThreadCount\>**

Size of the thread pool that executes the modules. Currently only the value 1 is valid because multi-threading is not yet implemented.

**\<clock\>**

Has the same functionality as the deprecated scheduler module: Make sure a given cycle-rate is followed by sleeping the remaining time or warn if a cycle was too long.
- attribute **enabled**: true/false, Only if enabled the clock has any effect on the execution
- attribute **unit**: hz/ms/us, Unit of the cycle rate (hertz, milli seconds, micro seconds)
- *content*: cycle rate (conversion example: 100 hz == 10 ms == 10000 us)

## \<modulesToLoad\>
All modules that should be loaded and executed.
- attribute **logLevel**: default log level for all modules (See attribute logLevel of \<module\>)

**\<module\>**
- attribute **logLevel**: minimum log level for the module (defaults to attribute logLevel of \<modulesToLoad\>)
- *content*: module name (See loadConfig.xml)
