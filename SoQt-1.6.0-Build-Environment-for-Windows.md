This page describes how to build version 1.6.0 of the SoQt GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [SoQt Build Instructions](#soqt-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build SoQt](#build-soqt)
  * [Install SoQt](#install-soqt)

# Dependencies

SoQt has the following dependencies:
* Qt 5.15.0
* CMake 3.10.2

# Download the Source

The Coin 3D SoQt source code resides on Github (https://github.com/magic-lantern-studio/soqt). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern git@github.com:magic-lantern-studio/soqt.git soqt
````

This will create the _soqt_ directory and set the branch to _magiclantern_, bringing in the _sogui_ modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D SoQt v1.6.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# SoQt Build Instructions

These instructions focus on building the SoQt GUI library using CMake. The instructions are geared towards a Windows 10 host development platform.

## Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

````
cmake -Hsoqt -Bsoqt_build -G "Visual Studio 15 2017" -A x64 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D;C:\Qt\5.15.0\msvc2017_64" -DSOQT_USE_QT5=TRUE -DSOQT_BUILD_DOCUMENTATION=OFF
````

>[!Note]
> If you are using the Qt installation instructions found on [Qt5.x Build Environment on Windows](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-Windows#qt-515-documentation),
> then you will need to modify the **CMAKE_PREFIX_PATH** to "-DCMAKE_PREFIX_PATH="C:\Coin3D;C:\Qt\Qt-5.15.14\qtbase".

This will create a **soqt_build** directory containing the build Makefile hierarchy. Qt 5.x.x will be used; make sure that _qmake_ is in your **PATH** environment variable so that cmake can find the version of Qt5 that you want to use (i.e. 'export PATH=$HOME/Qt/5.15.0/msvc2017_64/bin:$PATH').

## Build SoQt

Build the SoQt library, **SoQt.dll**:

````
cmake --build soqt_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
````

## Install SoQt

To install the library, header files and documentation, do the following:

````
cmake --build soqt_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
````

The library will be installed in _C:\Coin3D\lib\SoQt.dll_. The header files will be installed in the _C:\Coin3D\include_ directory. HTML pages are populated in the _???_ directory. The manual pages are installed into _/usr/local/man_.