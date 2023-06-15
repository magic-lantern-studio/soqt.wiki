This page describes how to build version 1.6.0 of the SoQt GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

> ℹ️ **_Note:_** These instructions work for both the Linux and MacOS platforms.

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
git clone --recurse-submodules --branch magiclantern https://github.com/magic-lantern-studio/soqt soqt
````

This will create the _soqt_ directory and set the branch to _magiclantern_, bringing in the _sogui_ modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D SoQt v1.6.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# SoQt Build Instructions

These instructions focus on building the SoQt GUI library using CMake. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

## Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

````
cmake -Hsoqt -Bsoqt_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH="/usr/local" -DSOQT_USE_QT5=TRUE -DSOQT_BUILD_DOCUMENTATION=OFF
````

This will create a **soqt_build** directory containing the build Makefile hierarchy. Qt 5.x.x will be used; make sure that _qmake_ is in your **PATH** environment variable so that cmake can find the version of Qt5 that you want to use (i.e. 'export PATH=$HOME/Qt/5.15.0/gcc_64/bin:$PATH').

:information_source: Note: To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

## Build SoQt

Build the SoQt library, **libSoQt.so**:

````
cd soqt_build
make
````

## Install SoQt

To install the library, header files and documentation, do the following:

````
make install
````

The library will be installed in _/usr/local/lib/libSoQt.so_. The header files will be installed in the _/usr/local/include_ directory. HTML pages are populated in the _/usr/local/share/doc/soqt/html_ directory. The manual pages are installed into _/usr/local/man_.