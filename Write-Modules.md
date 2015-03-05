###How to write a Module
At first you should know what a [[Module|Module]] means in LMS
//TODO

Structure:
One module:
 * modules
   * MODULE1
     * CMakeLists.txt

Two modules in one module container
 * modules
  * MODULE_CONTAINER
    * CMakeLists.txt
    * MODULE1
      * CMakeLists.txt
    * MODULE2
      * CMakeLists.txt