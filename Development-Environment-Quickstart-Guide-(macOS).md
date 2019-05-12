This quickstart guide will cover:
* setting up and maintaining a development environment, including installing compilers and SciPy dependencies;
* creating a personal fork of the SciPy repository on GitHub;
* using git to manage a local repository with development branches;
* performing an in-place build of SciPy; and 
* creating a virtual environment that adds this development version of SciPy to the Python path
on macOS.

Its companion videos [Anaconda SciPy Dev: Part I (macOS)](https://youtu.be/1rPOSNd0ULI) and [Anaconda SciPy Dev: Part II (macOS)](https://youtu.be/Faz29u5xIZc) show many of the steps being performed. This guide may diverge slightly from the videos over time with the goal of keeping this guide the simplest, up-to-date procedure.

_This guide assumes that you are starting without an existing Python 3 installation. If you already have Python 3, you might want to uninstall it first to avoid ambiguity over which Python version is being used at the command line. It is probably also possible to use your existing Python installation. This guide does not present the only way to set up a development environment; there are many valid choices of Python distribution, C/Fortran compiler, and installation options. The steps here can often be adapted for other choices, but we cannot provide documentation tailored for them._

1. Download, install, and test the latest release of the [Anaconda Distribution of Python](https://www.anaconda.com/distribution/).  
In addition to the latest version of Python 3, the Anaconda distribution includes dozens of the most popular Python packages for scientific computing, the Spyder integrated development environment (IDE), the `conda` package manager, and tools for managing virtual environments. 
1. (Optional) Install Apple Developer Tools. 
An easy way to do this is to [open a terminal window](https://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line), enter the command `xcode-select --install`, and follow the prompts. Apple Developer Tools includes [`git`](https://git-scm.com/), the software we need to download and manage the SciPy source code.
1. Browse to the [SciPy repository on GitHub](https://github.com/scipy/scipy) and [create your own fork](https://help.github.com/en/articles/fork-a-repo).
You might need to create a GitHub account if you don't already have one.
1. Browse to your fork.
Your fork will have a URL like [https://github.com/mdhaber/scipy](https://github.com/mdhaber/scipy), except with your GitHub username in place of "mdhaber".
1. Click the big, green "Clone or download" button, and copy the ".git" URL to the clipboard.
The URL will be the same as your fork's url, except it will end in ".git".
1. Create a folder for the SciPy source code in a convenient place on your computer. [Navigate to it in the terminal](https://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line).
1. Enter the command `git clone` followed by your fork's .git URL.
Note that this creates in the terminal's working directory a `scipy` folder containing the SciPy source code.
1. In the terminal, navigate into the `scipy` root directory (e.g. `cd scipy`).
1. (Optional) Install [Homebrew](https://brew.sh/).
Enter into the terminal<br>
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`<br>
or follow the installation instructions listed on the Homebrew website. 
Homebrew is a package manager for macOS that will help you download `gcc`, the software we will use to compile C, C++, and Fortran code included in SciPy.
1. (Optional) Use Homebrew to install `gcc` by entering the command `brew install gcc`.
1. Instead of installing Homebrew and using it to install `gcc`, you can install `gcc` with `conda`, the package manager that came with the Anaconda distribution of Python. Enter `conda install gcc` in the terminal.
1. If you didn't install Apple Developer tools above, you can install `git` with `conda`: `conda install git`.
1. In the terminal, update/upgrade all of SciPy's dependencies: `conda update setuptools wheel cython numpy matplotlib pytest`
1. (Optional) Check your present working directory by entering `pwd` at the terminal. You should be in the root `/scipy` directory, not in a directory ending `/scipy/scipy`.
1. Do an in-place build.
Enter `python3 setup.py build_ext --inplace`. <br>
This will compile the C, C++, and Fortran code that comes with SciPy.
We installed `python3` with Anaconda. `setup.py` is a script in the root directory of SciPy, which is why you have to be in the SciPy root directory to call it. `build_ext` is a command defined in `setup.py`, and `--inplace` is an option we'll use to ensure that the compiling happens in the SciPy directory you already have rather than some other folder on your computer.
1. Test the build: Enter `python3 runtests.py -v`
`runtests.py` is another script in the SciPy root directory. It runs a suite of tests that make sure SciPy is working as it should, and `-v` activates the `--verbose` option to show all the test output.

If the tests were successful, you now have a working development build of SciPy! You could stop here, but you would only be able to use this development build from within the SciPy root directory. This would be inconvenient, for instance, if you wrote a script to test your changes to SciPy but wanted to save them elsewhere on your computer. Without taking additional steps, this script would run using the version of SciPy that was distributed with Anaconda rather than the development version you just built.
(To be continued...)

