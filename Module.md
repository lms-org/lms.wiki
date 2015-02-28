###Modules
Modules are contained in the LMS/lms/external/modules/<ModuleContainer> directory.
They are specified by the [[loadConfig.xml|loadConfig]] inside <ModuleContainer>.
There can be one or more modules inside the <ModuleContainer>-folder.
For example you can have:
 * sockets (ModuleContainer)
   *socketclient (Module)
   *socketserver (Module)
or
 * Sheduler (ModuleContainer = Module)

Sometimes that folder is called module-folder and the modules inside that folder submodules. Nevertheless, don't care about the naming.
In the end you will notice that the framework just have to find the [[loadConfig.xml|loadConfig]] inside LMS/lms/external/modules/<ModuleContainer>. As you could define your code wherever you want using cmake.
Nevertheless, just keep the give setup and you will be fine :)

####Methods:
 * initialize();
   * called before the first cycle() call
   * Require datachannels here //TODO 
 * cycle()
   * run-method of the module
 * setSleep(bool spleep); //TODO not implemented yet
   * if a module is sleeping, it is still inside the execution-loop but isn't executed
 * destroy(); //TODO not sure how that method will be called
   * called before the module is removed from the execution-loop. 