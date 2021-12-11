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
If you don't have Python 3 already installed, it can be installed from Powershell or Command Prompt (running as administrator) as follows:

    choco install -y python

It will add `python` to your `PATH` automagically.

### Virtual Environment

It's considered good practice to work in virtual environments.  I use `venv` like this to create and activate environments:

    python -m venv [path\to\env]
    [path\to\env]\Scripts\activate[.bat|.ps1]

Remember this `path\to\venv` directory as it will be used later when we install OpenBLAS.

If you don't use a virtual environment, you may run into dependency management issues or run into file permissions errors when trying to install packages.  Whenever we install packages or use Python, this guide assumes that you have activated your virtual environment first.

### Microsoft Visual Studio Build Tools

If you already have Visual Studio Build Tools installed, you may skip this step.

Python uses VS build tools which can be installed from Powershell or Command Prompt (running as administrator) as follows (if you want to use Build Tools 2017, simply change the 9s to 7s):

    choco install -y visualstudio2019buildtools
    # (You might need to restart here)
    choco install -y visualstudio2019-workload-vctools # this one may take a while

### MinGW

If you already have a compatible Fortran compiler (`gfortran`, `flang`, etc.) on your PATH, you may skip this step.

We need a Fortran compiler to build SciPy.  It is frustratingly difficult to get a working Fortran compiler on Windows.  The simplest solution appears to be `gfortran` through MinGW.  It can be installed from Powershell or Command Prompt (running as administrator) as follows:

    choco install -y mingw

`gfortran` should now be on your `PATH`.  Either refresh the environment or open a new Powershell or Command Prompt.

## Install OpenBLAS

This step will require `git` to be installed on your system.  If you do not already have `git` installed, you can do so through chocolately:

    choco install -y git

We need BLAS/LAPACK, again a surprisingly difficult thing to do on Windows.  By far the easiest way to get BLAS/LAPACK is by copying what the Windows continuous integration pipeline does and download a pre-built OpenBLAS static library.

To get the scripts that are used to download the correct binaries, we'll need to first clone the SciPy repo into a directory of your choosing:

    git clone --recursive https://github.com/scipy/scipy
    cd scipy

To make sure we satisfy dependencies for everyone, we will get both the 32-bit and 64-bit versions.  Open up a Command Prompt, activate your virtual environment, and run the following:

    set OPENBLAS_DEST=[path\to\venv]\Lib
    set NPY_USE_BLAS_ILP64=0
    for /f "delims=" %A in ('python tools/openblas_support.py') do move %A %OPENBLAS_DEST%\openblas.a
    set NPY_USE_BLAS_ILP64=1
    for /f "delims=" %A in ('python tools/openblas_support.py') do move %A %OPENBLAS_DEST%\openblas64_.a

This creates `openblas.a` (and `openblas64_.a` for 64-bit builds) in the virtual environment library directory.

## Build SciPy

Ensure that the correct number of bits used.  If you have 64-bit build, set the following environment variable:

    set NPY_USE_BLAS_ILP64=1

If you are using a 32-bit build, you don't need to do anything, or if you're paranoid, you can set:

    set NPY_USE_BLAS_ILP64=0

Pythran is now enabled by default, but the correct clang directories need to be added to the PATH.  I haven't delved into this, so we will simply disable Pythran in this guide for now:

    set SCIPY_USE_PYTHRAN=0 

We should have already cloned the SciPy repo in the OpenBLAS step.  Now we want to install the Python dependencies required to build SciPy:

    python -m pip install setuptools numpy Cython pybind11 pytest pytest-xdist

Finally, let's build and test that everything worked:

    python setup.py build_ext --inplace
    python -c "import scipy"

# Uninstall

If you'd like to back out of this process at any time, simply change the `choco install [package]` commands to `choco uninstall [package]` commands to uninstall the packages.

For `venv`, there is no command to delete a virtual environment.  Simply deactivate and delete the `path\to\env` directory to remove it.  This will also delete the `openblas.a` (and `openblas64_.a`) libraries.
