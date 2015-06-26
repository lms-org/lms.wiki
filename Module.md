
Modules get initialized by the framework, get executed during cycle
time and have access to data channels and configs.

In config repos they are contained in *external/modules*. Each module should
be in it's own git repository.

The folder structure is standardized as followed:
- **src** - folder containing \*.cpp files
  - [[**interface.cpp**|interface.cpp]] - Interface for the framework
- **include** - folder containing \*.h files
- **configes** - folder containing default \*.lconf and \*.xml files
- **CMakeLists.txt** - Compile commands for CMake
- **README.md** - Module description and information in [Markdown syntax](https://help.github.com/articles/markdown-basics/)

## CMakeLists.txt
Example:
````cmake
set(SOURCES
  src/interface.cpp
  src/my_module.cpp
)

set (HEADERS
  include/my_module.h
)

include_directories(include)
add_library(my_module MODULE ${SOURCES} ${HEADERS})
target_link_libraries(my_module PRIVATE lms imaging)
````

The module should be linked with all libraries it's depending on and lms.

## Life cycle
- bool initialize()
  - Called before the first cycle() call
  - Get read or write access to data channels
  - Return false if initialization failed
- bool cycle()
  - run-method of the module
  - read from data channels, do computations and write into data channels
  - read configs
- bool destroy()
  - Called before the module is removed from the execution-loop

## Nesting modules
There can be one or more modules inside the <ModuleContainer>-folder.
For example you can have:
- sockets (ModuleContainer)
  - socketclient (Module)
  - socketserver (Module)
or
- scheduler (ModuleContainer = Module)
