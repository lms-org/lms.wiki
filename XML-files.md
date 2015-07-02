Starting with the idea of config repos a unified configuration file was needed.
This new file type includes the old `framework_conf.xml`, `loadConfig.xml` and
the various `*.lconf` files.

XML is a well-known extensible document format that's easy to parse and already
used to configure different applications.

## Example

_framework_conf.xml_

````xml
<framework>
  <execution>
    <multithreading enabled="true" threads="4" />
    <clock enabled="true" unit="hz" value="100" />
    <configMonitor enabled="true" />
    <profiling enabled="false" />
  </execution>
  <modulesToEnable logLevel="INFO">
    <module logLevel="WARN">scheduler</module>
    <module>image_importer</module>
  </modulesToEnable>

  <module>
    <name>my_camera</name>
    <realName>image_importer</realName>
    <writePriority>10</writePriority>
    <channelMapping from="IMAGE" to="RAW_CAMERA_IMAGE" />
    <config src="my_camera.lconf" />
  </module>

  <include src="scheduler.xml" />
</framework>
````

_scheduler.xml_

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

## `<execution>`
_Deprecating `<executionManager>`._

### `<multithreading>`

Size of the thread pool that executes the modules. Currently only the value 1 is
valid because multi-threading is not yet implemented.
- attribute **enabled** - true/false to enable/disable this feature
- attribute **threads** - number of threads to be created for the thread pool,
  e.g. 4 (put `auto` to use as many threads as your machine has CPU cores)

### `<clock>`

Has the same functionality as the deprecated scheduler module: Make sure a given
cycle-rate is followed by sleeping the remaining time or warn if a cycle was too
long.
- attribute **enabled**: true/false, Only if enabled the clock has any effect on
  the execution
- attribute **unit**: hz/ms/us, Unit of the cycle rate (hertz, milli seconds,
  micro seconds)
- attribute **value**: cycle rate (conversion example: 100 hz == 10 ms == 10000
  us)

### `<configMonitor>`

Enable config file monitoring. If config files change during execution the
corresponding module configs are updated.
- attribute **enabled** - true/false to enable or disable

### `<profiling>`

Enable module profiling. Profiled data can be accessed via datachannel
`"FRAMEWORK_INFO"` with data type `lms::type::FrameworkInfo`.
- attribute **enabled**: true/false enable or disable

## `<modulesToEnable>`
_Deprecating `<modulesToLoad>`._

All modules that should be loaded and executed.
- attribute **logLevel**: default log level for all modules (See attribute
  logLevel of `<module>`)

### `<module>`
- attribute **logLevel**: minimum log level for the module (defaults to
  attribute logLevel of `<modulesToEnable>`)
- *content*: module name (See `loadConfig.xml`)

## `<module>`
For each module that should be available there must be a module node.

### `<name>`
- *content*: Name of the module (used inside `<modulesToEnable>`)

### `<realName>`
- *content*: Real name of the module (If you instantiate modules multiple times
  you should use this tag to inform the framework where to look for the shared
  library.) On linux this will look for the shared library at
  `${BUILD}/external/modules/${realName}/lib${realName}.so`.

### `<libname>`
- *content*: Name of the shared library with platform dependent suffix and
  prefix. Together with `<libpath>` this tag is a more flexible alternative for
  `<realName>`. If `<realName>` is specified then `<libpath>` and `<libname>`
  will be ignored. If `<libname>` is ommitted then it defaults to `<name>`.

### `<libpath>`
- *content*: Path relative to `${BUILD}/external/modules/`. Don't include the
  file name, that's what `<libname>` is for. If `<libpath>` is omitted then it
  defaults to `<name>`. On linux this will look for the shared library at
  `${BUILD}/external/modules/${libpath}/lib${libname}.so`.

### `<writePriority>`
- *content*: Integer, defaults to 0. This priority is used when two modules have
  write access to a data channel. The module with the higher priority will be
  executed earlier in the cycle.

### `<executionType>`
- *content*: enum `ONLY_MAIN_THREAD`, `NEVER_MAIN_THREAD`. The module will be
  executed only on the main thread or only on threads in the thread pool. This
  is useful for modules using OGRE that should be executed only on main thread.
  Defaults to `NEVER_MAIN_THREAD`.

### `<channelMapping>`

If a module requests access to a datachannel then the request can be redirected
to another channel with this tag.
- attribute **from**: Requested datachannel
- attribute **to**: Redirect to this datachannel

### `<config>`
- optional attribute **name**: Name of the config, defaults to "default"
- optional attribute **src**: Path relative to the current file. The given file
  will be read as a LCONF file. If the src attribute is given then the node's
  content is ignored.
- optional attribute **user**: The config is only parsed for the specified
  system users. A comma-separated list of usernames can be given.
- *content*: Nodes containing config parameter.

## `<include>`
- attribute **src**: Path relative to the current file. The given file will be
  read as a unified XML config file.

## `<if>`
The *if*-tags get preprocessed before any other XML parsing. The content is
conditionally included or execluded to the XML content depending on the flags
given on startup.
- attribute **set**: a single flag. The flag must be set to evaluate the
  condition to true.
- attribute **notSet**: a single flag. The flag must not be set to evaluate the
  condition to true.
- attribute **anyOf**: comma-separated list of flags. One of the flags must be
  set to evaluate the condition to true.
- attribute **allOf**: comma-separated list of flags. All of the flags must be
  set to evaluate the condition to true.
- attribute **nothingOf**: comma-separated list of flags. None of the flags must
  be set to evaluate the condition to true.
