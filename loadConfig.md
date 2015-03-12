#loadConfig.xl
 * located config in lms/external/modules/<moduleContainer>/

Values used:
 * name: name of the module
 * libname: binary-library-name (name without extensions - prefix/suffix)
   * if the libname isn't given the name will be used instead as libname
   * has to be the same as in the CMakeLists.txt add_library(libname ...)
 * path: local path from the moduleContainer to the directory that contains the binary
 
It can look like:

````xml
<?xml version="1.0"?>
<modules>
	<module>
		<name>mymodule</name>
	</module>
</modules>

````xml
<?xml version="1.0"?>
<modules>
	<module>
		<name>camera_importer_1</name>
		<libname>camera_importer</libname>
	</module>
        <module>
		<name>camera_importer_2</name>
		<libname>camera_importer</libname>
	</module>
</modules>
````

````xml
<modules>
	<module>
		<name>socket_server</name>
		<path>socketclient</path>
	</module>
        <module>
		<name>socket_client</name>
		<path>socketclient</path>
	</module>
</modules>
````