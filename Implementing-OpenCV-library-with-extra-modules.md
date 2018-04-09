If you need to use extra modules, which are not included in a standard package of OpenCV, then you need to build the hole library from the source code. This is installation example for Windows system, using [CMake](https://cmake.org/download/) and Microsoft Visual Studio

## Download zip or clone
* [OpenCV](https://github.com/opencv/opencv)
* [OpenCV_contrib](https://github.com/opencv/opencv_contrib)

## Generate libraries
1. Open Cmake gui, in the **SOURCE CODE** field write the path to OpenCV source
1. Press **Cofigure** button and choose the right Visual Studio version. _Pay attention to the 32-bit/64-bit option difference_
1. In the upper window choose the option you're willing to install
1. In the field **OPENCV_EXTRA_MODULES_PATH** write the path to your _opencv_contrib/modules_ directory
1. Press **Cofigure** again and choose the option from a loaded modules, you would like to implement
1. Press **Generate** button
1. After all, in your **BUILD THE BINARIES** directory you will have many files, and one of them - is a VS project, that need to be opened in the IDE
1. When all files are loaded, choose the directory **ALL_BUILD** and build it in both, Debug and Release modes
1. Later on, do same build operations to **INSTALL** directory

## Using the library
In your created directory, open install folder - there are built and ready to use libraries, as if you download openv-3.*.*.exe file from [OpenCV webcite](https://opencv.org/releases.html) and execute it (It only contains main library, without extension modules) 

[Video tutorial](https://www.youtube.com/watch?v=fIpTks0G2m0&index=11&list=PLAp0ZhYvW6XbEveYeefGSuLhaPlFML9gP) on this topic 