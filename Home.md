Welcome to the fica wiki!

# Prerequisites

The prerequisites to build `fica` are the following: 

### [cmake](https://cmake.org/): version 13.0 or above. 

#### C++ compiler: 
- GCC: version 4.8 or newer for Linux/MacOS.
- Microsoft Visual C++: 2012 or newer for Windows

# Getting Started

To build `fica`, first, clone the repository to a directory.

## Generating build configurations

Open a terminal and use the following command:

``cmake PATH/TO/FICA -DCMAKE_BUILD_TYPE=Release``

**doing so in a directory different from where `fica` sources were cloned is recommended**

## Building on Linux/MacOS

To build the libfica Shared Object on Linux/MacOS just use the ``make`` command on the directory where cmake created the build configuration. 

## Building on Windows

To build the fica Dynamic-link library on windows, open the solution on visual studio (fica.sln), then change the configuration to ``Release`` mode instead of ``Debug``.

Right click on the `fica` project on Solution Explorer and click on `Build`.

This generates a subdirectory on the directory that contains ``fica.sln`` named Release, there you'll find ``fica.dll``

## API Documentation

The API documentation can be found [here](https://github.com/fica-ps/fica/wiki/API-Documentation)
