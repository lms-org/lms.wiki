# Unified config files
Starting with the idea of config repos a unified configuration file was needed. This new file type includes the old framework_conf.xml, loadConfig.xml and the various *.lconf files.

XML is a well-known extensible document format that's easy to parse and already used to configure different applications.

## Example framework_conf.xml
````xml
<framework>
  <execution>
    <maxThreadCount> 1 </maxThreadCount>
    <clock enabled="true" unit="hz">100</clock>
  </execution>
  <modulesToLoad>
    <module>scheduler</module>
  </modulesToLoad>
	
  <include src="scheduler.xml" />
</framework>
````

## Example framework_conf.xml
````xml
<framework>
  <module>
    <name>scheduler</name>
    <config src="scheduler.lconf" />
    <config>
      <bla>a</bla>
      <moin>12345</moin>
    </config>
  </module>
</framework>
````