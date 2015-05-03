@DEPRECATED
#loadConfig.xml
 * located config in lms/external/modules/<moduleContainer>/

Values used:
 * name: name of the module
 * libname: binary-library-name (name without extensions - prefix/suffix)
   * if the libname isn't given the name will be used instead as libname
   * has to be the same as in the CMakeLists.txt add_library(libname ...)
 * path: local path from the moduleContainer to the directory that contains the binary
 
Examples:
* name is the same as the libname
* the binary is located in the <moduleContainer>
````xml
<?xml version="1.0"?>
<modules>
	<module>
		<name>mymodule</name>
	</module>
</modules>
````

 * There are two modules available that share one binary
 * the binary is located in the <moduleContainer>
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

* name is the same as the libname
* the binaries are located in the <moduleContainer>/socketclient and <moduleContainer>socketserver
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