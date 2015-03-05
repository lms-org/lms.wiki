###Adding [[Libraries|Library]] and [[Modules|Module]]
###Get the source:
####Using git:
All modules and libraries are available via git.
Just go in the libraries or modules directory (lms/external/...) and clone the repo

####Via copy-paste:
If you don't want to use git, you can also just download the source and copy it to:
 * LMS/lms/external/libraries if it's a [[Library|Library]]
 * LMS/lms/external/modules if it's a [[Module|Module]]
The rest will be done by the framework itself :)


####Via script or gui:
//TODO write script or gui that handles it :)

###Build them:
###How to compile them:
To add them to the compile-tree, create CMakeData.txt next to the CMakeLists.txt in the modules/libraries directory. Check out the CMakeLists.txt what the content has to be of that file.
If you are adding modules your file could look like:

    set(MODULES
        mod1
        mod2
    #    dontCompileThatModule
    )