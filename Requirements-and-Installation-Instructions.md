Requirements and Installation Instructions
==========================================

## Supported OSes

Our current roadmap is to support the latest versions of the popular flavors of UNIX/Linux (including Mac OS X). If you need to run Pilot on Windows or other embedded systems, please send us an email on the mailing list.

Currently we support Pilot on the following operating systems:

1. Red Hat Enterprise Linux / CentOS 7 (gcc 4.8.5)

The following OSes are supported on a best effort basis:

1. Mac OS X Version 10.11 El Capitan (Apple LLVM version 7.3.0 (clang-703.0.29))
2. Ubuntu 16.04 LTS x86-64 (gcc 5.3.1-14ubuntu2)

Pilot should work on modern *nix systems that have a decent C++ compiler. Please feel free to send an email to the mailing list to share your experience if you have tested Pilot on other systems.

## Development Requirements

Pilot requires a modern C++ compiler, CMake, ncurses, and the boost C++ library. Pilot also uses readline and lua to provide a script environment so you can write and run your own control or analytical scripts. Doxygen, graphviz, and matplotlib are needed for building the documentation.

It also uses libcdk for the text UI and gtest (Google Test) for running test cases. Both libraries will be automatically installed when you run ``make'' for the first time.

Additionally, if you want to plot the results from some sample programs, you will need Python 2.* and matplotlib.

### Set Up Your System
#### Red Hat Enterprise Linux / CentOS 7

The easiest way is to use the included Ansible playbook to bootstrap the development environment. But please be warned that the Ansible playbook alters your system by installing RPM packages. It also installs specific versions of cmake and Boost to /opt, which may not be what you like. So the Ansible playbook is best for dedicated development hosts or Docker containers, and should be used with care in complex environments.

The following is manual steps:

First enable the EPEL repository and install basic packages:

- yum install epel-release
- yum install gcc-c++ graphviz ncurses-devel lua-devel readline-devel patch

We need to install a recent version (3.x) of CMake. Go to https://cmake.org/download/ and download it. For instance:

- wget https://cmake.org/files/v3.5/cmake-3.5.2-Linux-x86_64.sh
- bash cmake-3.5.2-Linux-x86_64.sh

After that you can add the binary of cmake to PATH to make it easier to run.

Next we need to install a recent version of Boost (RHEL7 shipped with old Boost 1.53.0):

1.  download the latest Boost source and unpack it to, say, `~/boost_1_59_0`
2.  `cd ~/boost_1_59_0; ./bootstrap.sh --prefix=/usr/local/`
3.  `./b2 -j4 variant=release link=static install`
4.  `sudo ./b2 install`

Optional packages for compiling documentation, doing tests, and running evaluation scripts: `doxygen valgrind numpy python-matplotlib`

#### Mac OS X
1.  For Mac, make sure you have the latest Xcode and command line development tools installed.
2.  Install the required tools. If you are using [MacPort](https://www.macports.org/) you can install the following packages:

- sudo port install cmake boost graphviz ncurses lua readline

The following Python packages are not needed for the function of Pilot, but they are needed if you'd like to run the test and evaluation scripts in the lib/test directory: `numpy matplotlib`.

If you know how to install these tools using Homebrew or Fink please add the respective instructions here.

The boost library from MacPort does not build some static libraries. So if you plan to build a statically linked pilot binary (e.g. for packaging and distributing to other Mac users), please install the boost C++ library from the source. The following steps are tested with [Boost 1.59.0](http://www.boost.org/users/history/version_1_59_0.html):

1.  download the latest Boost source and unpack it to, say, `~/boost_1_59_0`
2.  `cd ~/boost_1_59_0; ./bootstrap.sh --prefix=/usr/local/`
3.  `./b2 -j4 variant=release link=static install`
4.  `sudo ./b2 install`

#### Ubuntu

Install the following packages:

- sudo apt-get install git cmake libboost-all-dev g++ graphviz libncurses5-dev liblua5.3-dev libreadline-dev

Optional packages for compiling documentation, doing tests, and running evaluation scripts: `doxygen python-matplotlib valgrind python-numpy`. You can also install `dh-make` if you need to build the deb package.

## Building Pilot

1. mkdir build
2. cd build
3. cmake ..
4. make

And you can optionally run test cases:

*  ctest -R unit_test (Only run unit tests, this should be fast)

or

*  make test (To run all the test cases. Some of the functional test cases may need a few minutes and a couple of GB disk space in /tmp)

You can add `-DCMAKE_BUILD_TYPE=Debug` to step 3 if you need to disable the
compiler optimization for debugging purposes. The default build type is RelWithDebInfo, which enables both optimization and debug info.

If you need to use a specific boost installation, add `-DBOOST_ROOT=/path/to/install/boost` to step 3.

If you need to build statically linked libraries, which will not require libboost libraries, add `-DBoost_USE_STATIC_LIBS=ON` to step 3.