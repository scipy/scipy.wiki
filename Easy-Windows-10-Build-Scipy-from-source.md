# Windows 10 Scipy Development Environment

This document is based on [this guide](http://scipy.github.io/devdocs/building/windows.html).  This variant is not meant to replace that guide but rather provide an easier alternative for users that have simple, expected configurations.  Using package managers as described in this guide will modify your `PATH` unless you look up how to prevent it from doing that.  This is fine for me and probably for most, but if you want more control over your tools, the other guide might be for you.

NOTE: Beware of [Quick Edit Hangs](https://stackoverflow.com/questions/33883530/why-is-my-command-prompt-freezing-on-windows-10) during long, unattended builds.  This is a frustrating issue that I keep running into.

## Prerequisites

### Chocolatey Package Manager
Windows does not have a great built-in package management solution.  To simplify things, we will use [chocolatey](https://chocolatey.org).  It will also choose the correct architecture for you (32- or 64-bit).  This guide is tested using the 64-bit variant.

Open up Powershell as an administrator and enter the following command to install `chocolately`:

    Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

After running, the `choco` command will be available from any command prompt or Powershell.  You can continue to use this same Powershell window to install the remaining dependencies or open up a new command prompt.

### Python
If you don't have Python 3 already installed, it can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y python

It will add `python` to your `PATH` automagically.

### Virtual Environment (optional)

It's considered good practice to work in virtual environments.  I use `venv` like this to create and activate environments:

    python -m venv path\to\env
    path\to\env\Scripts\activate[.bat|.ps1]

Whenever we install packages or use python, this guide assumes that you have activated your virtual environment first.

### Microsoft Visual Studio Build Tools
Python uses VS build tools which can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y visualstudio2019buildtools
    choco install -y visualstudio2019-workload-vctools # this one may take a while

If you want to use Build Tools 2017, simply change the 9s to 7s in the above commands.

### MinGW
We need a Fortran compiler to build SciPy.  This is frustratingly difficult on Windows.  We can get `gfortran` through MinGW.  It can be installed from Powershell/cmd (running as administrator) as follows:

    choco install -y mingw

`gfortran` should now be on your `PATH`.  Either refresh the environment or open a new Powershell/cmd.

## Install OpenBLAS

We need BLAS/LAPACK, and by far the easiest way to do this is by copying with the Windows continuous integration pipeline does.

There are differences between the 32 and 64 bit builds of OpenBLAS.  If you are using 64-bit Python, you need both the 32 and 64-bit versions.  If you have a 32-bit Python, you only need the 32-bit build.  Follow the subsection for your build:

### 32-bit

    set NPY_USE_BLAS_ILP64=0
    python tools/openblas_support.py
    # move file to openblas.a

### 64-bit

    set NPY_USE_BLAS_ILP64=0
    python tools/openblas_support.py
    # move file to openblas.a
    set NPY_USE_BLAS_ILP64=1
    python tools/openblas_support.py
    # move file to openblas64_.a

This creates `openblas.a` (and `openblas64_.a` for 64-bit builds) in the 

## Build SciPy

Ensure that the correct number of bits used.  If you have 64-bit build, set the following environment variable:

    set NPY_USE_BLAS_ILP64=1

If you are using a 32-bit build, you don't need to do anything, or if you're paranoid, you can set:

    set NPY_USE_BLAS_ILP64=0

Now clone the SciPy repo into a directory of your choosing:

    git clone --recursive https://github.com/scipy/scipy
    cd scipy

Now we want to install the Python dependencies:

    python -m pip install setuptools numpy Cython pybind11 pytest pytest-xdist

Finally, let's build:

    python runtests.py