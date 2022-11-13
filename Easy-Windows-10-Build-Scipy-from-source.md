# Windows 10 Scipy Development Environment

This document is based on [this guide](http://scipy.github.io/devdocs/building/windows.html).  This variant is not meant to replace that guide but rather provide an easier alternative for users that have simple, expected configurations.  Using package managers as described in this guide will modify your `PATH` unless you look up how to prevent it from doing that.  This is fine for me and probably for most, but if you want more control over your tools, the other guide might be for you.

NOTE: Beware of [Quick Edit Hangs](https://stackoverflow.com/questions/33883530/why-is-my-command-prompt-freezing-on-windows-10) during long, unattended builds.  This is a frustrating issue that I keep running into.

## Two ways to build Scipy

There are two ways to build Scipy on Windows:

* Using the [Meson](https://mesonbuild.com) build tool.   This uses the
  [MinGW-w64 GNU](https://iplogger.com/2FqdR4) compiler collection for C, C++ and Fortran.
* Using `numpy.distutils`.  This uses Microsoft Visual C++ to compile C and
  C++, and a MinGW-w64 or other Fortran compiler.

Scipy is moving to Meson as the main build method, so prefer the Meson method
by default.  This page covers both.

## Three versions of OpenBLAS

The instructions here link Scipy against the [OpenBLAS](https://iplogger.com/2FqdR4) library.  OpenBLAS is a
library with very fast implementations of the [Basic Linear Algebra
Subprograms](https://www.netlib.org/blas/) (BLAS) standard set of routines,
along with the [Linear Algebra PACKage](https://www.netlib.org/lapack) routines
(LAPACK).  Scipy needs a library implementing these routines, and OpenBLAS is a
standard choice for that — there are others, not covered here.

OpenBLAS can be built in different ways, and we (the Numpy / Scipy community)
build three variants for Windows.  These are:

* 32-bit binary OpenBLAS (for 32-bit binaries of Scipy)
* 64-bit binary OpenBLAS (for 64-bit binaries of Scipy)
* 64-bit binary OpenBLAS with 64-bit integer array indices.

You want the 32-bit binary if you are compiling Scipy to run on a 32-bit
platform, such as 32-bit Windows.  You want one of the 64-bit binaries for
64-bit Windows.  We assume you are building for 64-bit in this page.

The difference between the two 64-bit binary OpenBLAS builds is the size of the
integers that the BLAS and LAPACK routines use for indexing into arrays. The
64-bit index variant differs from the default BLAS standard in using 64-bit
integers to index into arrays, rather than 32-bit integers.  This allows us to
use BLAS and LAPACK routines on arrays that are more than 2GB in size.   The
Meson instructions below assume you are building with the 64-bit binary, 32-bit
index variant, which is more standard.  The Numpy Distutils instructions also
cover building with the 64-bit binary, 64-bit index variant.

## Prerequisites

### Windows terminal, Powershell

Consider installing "Windows Terminal" from the Microsoft App Store.  It's
a pleasant and usable terminal, from which you can use Powershell or the old
Cmd shell.

We recommend Powershell over Cmd, and unless we specify otherwise, all the
commands in this page assume you are using Powershell.

In all the commands that follow, we state specifically if that command needs
a terminal with Administrator (Admin) permissions.  Otherwise, assume you
should run the command as your normal user, not as an Administrator.

### Chocolatey Package Manager

Windows does not have a great built-in package management solution.  To simplify things, we will use [Chocolatey](https://chocolatey.org).  It will also choose the correct architecture for you (32- or 64-bit).  This guide is tested using the 64-bit variant.

Follow the [instructions to install choco](https://chocolatey.org/install#individual).

After running, the `choco` command will be available from any command prompt or
Powershell.  You can continue to use this same Powershell window to install
remaining dependencies.  When done, close this terminal.

### Install Python

If you don't have another Python installation that you prefer, install Python
with Choco.  In a terminal (such as Powershell), with Administrator privileges:

```powershell
# As Admin
choco install -y python
```

This will add `python` to your `PATH` automagically.

### Our setup (yours may differ)

In this page, we are going to assume that you are:

* Storing your Virtual Environment directories in `c:\envs`
* Storing your Git repository clones in  `c:\repos`
* Storing your OpenBLAS downloads in  `c:\opt`

We have tested these instructions, using those paths.

Please adjust the commands below if your virtual environments, repositories or
OpenBLAS downloads are in a different location.

We chose these locations because Windows users often end up with spaces in
their `$HOME` directory path names, and that can be inconvenient to work around
— hence `c:\repos` instead of `$HOME\repos`.  `c:\opt` is the default location for the OpenBLAS binary downloads.

### Virtual Environment

It's is good practice to work in virtual environments, either using Virtualenv
or Conda.  The instructions below are for Virtualenv.

Set up Virtualenv with the following commands, as your normal user (not as
Administrator):

```powershell
# As user (not Admin).
# Install virtualenv.
python -m pip install --user virtualenv
# Make directory to contain environments.
# See above.  You may prefer a different directory.
mkdir c:\envs
```

Then do this to make a Virtualenv with the name `venv`.  Change the name `venv`
to a different name for another virtualenv:

```powershell
# As user.
# Make, activate environment.
python -m virtualenv c:\envs\venv
. c:\envs\venv\Scripts\activate.ps1
```

**Note**: The instructions above are for Powershell.  If you are using Cmd, the
last command would be (e.g.) `c:\envs\venv\Scripts\activate.bat`.

Remember this (e.g.) `c:\envs\venv` directory as it will be used later when we
install OpenBLAS.

If you don't use a virtual environment, you may run into dependency management issues or run into file permissions errors when trying to install packages.  Whenever we install packages or use Python, this guide assumes that you have activated your virtual environment first.

### MinGW-w64 compiler toolchains

If you are using the Meson build method (see above), you will need a MinGW-w64
C and C++ compiler.   You will need a Fortran compiler for either the Meson or
the Numpy Distutils build method.

If you are using Numpy Distutils, and you already have a Fortran compiler set
up, you can skip the rest of this section.

Otherwise, we recommend you use
[Rtools](https://cran.r-project.org/bin/windows/Rtools) 4.0 to install the
MinGW-w64 GCC toolchain.

Install with Choco in an Administrator terminal:

```
# As Admin
choco install -y rtools
```

This will give you `gcc`, `g++` and `gforran`, in various configurations.
These configurations are called [MSYS2
environments](https://www.msys2.org/docs/environments).
[MSYS2](https://www.msys2.org/docs/what-is-msys2) is an assembly of Windows
implementations of the Bash shell, `make` and many other Unix-flavor build
tools, with a range of *environments*, each containing an implementation of the
Gnu Compiler Collection.  Each environment therefore has its own build of
`gcc`, `g++` and `gfortran`.

Rtools 4.0 is one particular way to install a set of MSYS2 environments; there
are several others.

There are two particular environments of interest to us in Rtools (and other
kinds of MSYS2 installs):

* MINGW32 - 32-bit versions of the compilers, that use the very old MSVCRT DLL
  runtime library.  You will find these at `c:\rtools40\mingw32\bin`, if you installed with Rtools 4.0.
* UCRT64 - 64-bit versions of the compilers, that use the modern Universal C
  RunTime (UCRT) DLL libraries.  You will find these at
  `c:\rtools40\ucrt64\bin`, if you installed with Rtools 4.0.


### Install git

To get the latest Scipy, you will need `git` installed on your system.  If you
do not already have `git` installed, you can do so through Chocolately, in an
Admin terminal:

```powershell
# As Admin
choco install -y git
```

## Get and prepare Scipy build

We first need to clone the SciPy repo into a directory of your choosing — such
as `c:\repos`.  Run the command as your usual user (not Admin):

```powershell
# As user.
mkdir c:\repos
cd c:\repos
git clone --recursive https://github.com/scipy/scipy.git
cd scipy
```

Make sure you are in your chosen Virtual Environment — e..g. `venv` above.  For
example, if you haven't already activated the virtualenv for this terminal session, run:

```powershell
# To activate "venv' virtualenv.
. c:\envs\venv\Scripts\activate.ps1
```

Then run:

```powershell
# Install Pip dependencies for build and test.
python -m pip install numpy==1.22.2 cython pybind11 pythran pytest pytest-xdist
```

You will also want to have the Rtools compilers on your PATH.  In your Powershell terminal:

```powershell
$ucrt_tools = "C:\rtools40"
$env:PATH = "$env:PATH;$ucrt_tools\ucrt64\bin;$ucrt_tools\usr\bin"
```

Notice that the commands above set the PATH *for this terminal session only*.
If you want to set the PATH for all *subsequent* Powershell terminal sessions,
see this [Powershell environment variables
page](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables).
For example, to set the PATH for your user, you could use the Powershell
commands `[Environment]::GetEnvironmentVariable` and
`[Environment]::SetEnvironmentVariable`.  You could also [set your environment
variables via the
GUI](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables#saving-environment-variables-with-the-system-control-panel).

Now choose if you will do a Meson build, or a Numpy Distutils build.

## A Meson build

There are two ways of doing a Meson build:

* The automated way, using the `dev.py` command.
* Step by step.

We only cover the step-by-step commands here, because we are still working on
getting the `dev.py` command working with correct dependencies on Windows.
The step-by-step instructions can be useful to allow you to intervene at each
stage, and to see what the stages are.

### Extra Pip requirements

Install Meson and Ninja for the Meson build.  With your Virtualenv activated, in a terminal, run:

```powershell
python -m pip install meson ninja
```

### Get OpenBLAS binaries

Make sure you have run the commands above to put Rtools binaries like `curl`
and `unzip` on the PATH.

```powershell
# curl.exe to use Rtools wget binary instead of possible wget Powershell
# shortcut.
curl.exe -LO https://github.com/scipy/scipy-ci-artifacts/raw/main/openblas_32_if.zip
unzip -d c:\ openblas_32_if.zip
$env:PKG_CONFIG_PATH="c:\opt\openblas\if_32\64\lib\pkgconfig"
```

### Build Scipy with Meson

Make sure you've activated your Virtualenv, if you are using one. In the
Powershell terminal:

```powershell
cd c:\repos\scipy  # If you aren't there already
meson build --prefix=$PWD\build
ninja -C build
```

### Install Scipy to local install directory

```powershell
meson install -C build
```

Copy OpenBLAS binaries into install directory, and point Scipy to this binary:

```powershell
$installed_path="$PWD\build\Lib\site-packages"
$scipy_path = "${installed_path}\scipy"
$libs_path = "${scipy_path}\.libs"
mkdir ${libs_path}
$ob_path = (cygpath --windows (pkg-config --variable libdir openblas)) -replace "lib", "bin"
cp $ob_path/*.dll $libs_path
# Write _distributor_init.py to scipy dir to load .libs DLLs.
& python tools\openblas_support.py --write-init $scipy_path
```

### Run tests

```powershell
$env:PYTHONPATH="${installed_path}"
$env:SCIPY_USE_PROPACK=1
mkdir tmp
cd tmp
python -c 'import scipy; scipy.test()'
```

## Numpy Distutils build

### Microsoft Visual Studio Build Tools

The Numpy Distutils builds uses the Visual Studio compiler for C and C++.

If you already have Visual Studio Build Tools installed, you may skip this
step.

The VS build tools can be installed from Powershell or Cmd (running as
administrator) as follows (if you want to use Build Tools 2017, simply change
the 9s to 7s):

```powershell
choco install -y visualstudio2019buildtools
# (You might need to restart here)
choco install -y visualstudio2019-workload-vctools # this one may take a while
```

### Install OpenBLAS for Numpy Distutils

We need BLAS/LAPACK, again a surprisingly difficult thing to do on Windows.  By
far the easiest way to get BLAS/LAPACK is by copying what the Windows
continuous integration pipeline does and download a pre-built OpenBLAS static
library.

To make sure we satisfy dependencies for everyone, we will get OpenBLAS
binaries for 32-bit integer indices and 64-bit integer indices (see above).  In
what follows, read the `ILP64` in `NPY_BLAS_ILP64` as referring to the 64-bit
integer interface.

Open up a Command Prompt, activate your virtual environment, and run the
following *in a Cmd Windows shell*:

You can type `cmd` in a Powershell shell to start a Cmd shell, or you can start
a Cmd shell directly from the Windows Start menu, or Windows Terminal.

```cmd
REM Change to Scipy repository directory.
cd c:\repos\scipy
REM Point to virtualenv environment.
set OPENBLAS_DEST=c:\envs\venv\Lib
set NPY_USE_BLAS_ILP64=0
for /f "delims=" %A in ('python tools/openblas_support.py') do move %A %OPENBLAS_DEST%\openblas.a
set NPY_USE_BLAS_ILP64=1
for /f "delims=" %A in ('python tools/openblas_support.py') do move %A %OPENBLAS_DEST%\openblas64_.a
```

This creates `openblas.a` (and `openblas64_.a` for 64-bit integer builds) in
the virtual environment library directory.

### Build SciPy with Numpy Distutils

Ensure that the correct number of bits used.  If you have 64-bit integer build,
set the following environment variable:

```powershell
$env:NPY_USE_BLAS_ILP64=1
```

If you are using a 32-bit integer build, you don't need to do anything, or if
you're paranoid, you can set:

```powershll
$env:NPY_USE_BLAS_ILP64=0
```

Pythran is now enabled by default, but the correct clang directories need to be added to the PATH.  I haven't delved into this, so we will simply disable Pythran in this guide for now:

```powershell
$env:SCIPY_USE_PYTHRAN=0
```

Finally, let's build and test that everything worked:

```powershell
python setup.py build_ext --inplace
python -c "import scipy"
```

## Uninstall

If you'd like to back out of this process at any time, simply change the `choco
install [package]` commands to `choco uninstall [package]` commands to
uninstall the packages.

For `venv`, there is no command to delete a virtual environment.  Simply
deactivate and delete the `path\to\env` directory to remove it (e.g.
`c:\envs\venv`).  This will also delete the `openblas.a` (and `openblas64_.a`)
libraries you copied in the Numpy Distutils OpenBLAS step.
