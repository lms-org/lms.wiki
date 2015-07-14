## Help
Get an overview over all command line interface options with

```sh
./lms --help
```

## Flags
Flags allow conditional includes of XML fragments. The flags are checked in
`<if>` tags.

Example:
```sh
./lms --flags=norender,fun
```

Now the flags *norender* and *fun* are set. In XML you can check them like this:

```xml
<if set="fun">
  <include src="fun.xml" />
</if>

<if notSet="norender">
  <module>image_renderer</module>
</if>
```

## Profiling
Profiling is a framework feature that measures the execution time of all
modules and the whole cycle and outputs the results on the logger.

```sh
./lms --profiling
```

## Config monitor
Monitor config files and change them as needed.

```sh
./lms --config-monitor
```
