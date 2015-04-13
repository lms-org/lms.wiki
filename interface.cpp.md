# interface.cpp

The interface.cpp is included in every module's source folder and is the interface between the core framework and a module.

Example code:

````c++
#include <your_module.h>

// prevent C++ name mangling
extern "C" {

/**
 * @brief Interface to module
 *
 * @return pointer to a newly created module instance
 */
void* getInstance () {
  // create a new instance of your module's main class.
  return new YourModule();
}

}
````

The getInstance function will be called by lms::Loader during framework startup.