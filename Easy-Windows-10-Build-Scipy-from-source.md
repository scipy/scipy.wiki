# Windows 10 Scipy Development Environment

This document is based on [this guide](http://scipy.github.io/devdocs/building/windows.html).  This variant is not meant to replace that guide but rather provide an easier alternative.  Using package managers as described in this guide will modify your `PATH` unless you look up how to prevent it from doing that.  This is fine for me and probably for most, but if you want more control over your tools, the other guide might be for you.

## Prerequisites

### Chocolatey Package Manager
Windows does not have a great built-in package management solution.  To simplify things, we will use [chocolatey](https://chocolatey.org).  It will also choose the correct architecture for you (32- or 64-bit).

Open up Powershell as an administrator and enter the following command to install `chocolately`:

    Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

After running, the `choco` command will be available from any command prompt or Powershell.  You can continue to use this same Powershell window to install the remaining dependencies.

### Python
If you don't have Python 3 already installed, it can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y python

It will add `python` to your `PATH` automagically.

### Microsoft Visual Studio Build Tools
Python uses VS build tools which can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y visualstudio2019buildtools
    choco install -y visualstudio2019-workload-vctools # this one may take a while

If you want to use Build Tools 2017, simply change the 9s to 7s in the above commands.

### CMake
CMake is required for building OpenBLAS.  It can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y cmake --installargs '"ADD_CMAKE_TO_PATH=System"'

The extra `installargs` is necessary as `cmake` is otherwise not automatically added to your `PATH`.

### Ninja
Ninja is the [recommended](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio) CMake generator for OpenBLAS.  It can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y ninja

### MinGW
The reason we use MinGW as opposed to Clang or MSVC to build OpenBLAS is because it's the easiest way to get a Fortran compiler.  MinGW packages `gcc` and `gfortran` which we will also use build OpenBLAS.   It can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y mingw

`gcc` and `gfortran` should now be on your `PATH`.  We should now be ready to build OpenBLAS.

## Install OpenBLAS

NOTE: Beware of [Quick Edit Hangs](https://stackoverflow.com/questions/33883530/why-is-my-command-prompt-freezing-on-windows-10) during long, unattended builds.

TODO: trying using flags given [here](http://scipy.github.io/devdocs/building/windows.html) for Fortran.  Failing some unit tests without them.

Open up the command prompt and clone the OpenBLAS repo into a directory of your choosing by running the following command:

    git clone --recursive https://github.com/xianyi/OpenBLAS.git

Build by running the following:

    cd OpenBLAS
    refreshenv # to make sure all choco PATH changes are loaded
    cmake -E make_directory build
    cd build
    cmake -E env CXXFLAGS="-O2 -mtune=generic -fno-asynchronous-unwind-tables" cmake .. -G "Ninja" -DCMAKE_C_COMPILER=gcc -DCMAKE_Fortran_COMPILER=gfortran -DBUILD_WITHOUT_LAPACK=no -DNOFORTRAN=0 -DDYNAMIC_ARCH=0 -DUSE_THREAD=1 -DNO_WARMUP=1 -DUSE_OPENMP=0 -DFCOMMON_OPT="-O2 -mtune=generic -fno-asynchronous-unwind-tables -frecursive -ffpe-summary=invalid,zero" -DCMAKE_BUILD_TYPE=Release
    
    # this next line will take a while,
    # add  `-j[num_proc]` if you want to build in parallel
    cmake --build . --config Release #-j32

This creates `libopenblas.a` in the `build` directory, however we want to rename it `openblas.a` and move it somewhere that Python will be able to get at it.  We can do that with the following commands:

    cmake --install . --prefix C:\opt -v # install build files in C:\opt
    rename C:\opt\lib\libopenblas.a openblas.a # rename to openblas.a
    #setx PATH "%PATH%;C:\opt\lib" # add C:\opt\lib to PATH; use /M option to add to PATH for all users

NOTE: adding the install folder to `PATH` does not seem to work the way I want it to.  The workaround right now is to copy manually into `C:\` -- not elegant, but works for now while I investigate.

## Build scipy
Clone the scipy repo into a directory of your choosing:

    git clone --recursive https://github.com/scipy/scipy
    cd scipy

Good practice is to use virtual environments.  I use `venv` because it comes in the box, if you use `conda`, `virtualenv`, etc. check with them for how to create a virtual environment:

    python -m venv \path\to\scipy\env
    \path\to\scipy\env\Scripts\activate.bat # this will be Activate.ps1 for Powershell

Now we want to install the Python dependencies:

    python -m pip install wheel setuptools numpy Cython pybind11 pytest pytest-xdist

Finally, let's build scipy:

    python setup.py build # this will take a while

You can further install the build scipy by running:

    python setup.py install