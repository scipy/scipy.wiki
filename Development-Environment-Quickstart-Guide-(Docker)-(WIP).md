This document shows how to start developing SciPy in a Docker container. 

## Docker
Docker is a program for running Linux virtual machines within a host operating system. There are Docker hosts for several OS's including macOS, Linux, 
and Windows. [You can find the installation instructions here](https://docs.docker.com/install/)

## Setup a copy of the scipy repository on your computer
Instructions listed here are intended for entry into a Terminal window, or a Windows Command window. We will use *Terminal window* as a collective term.

1) Browse to the SciPy repository on GitHub and create your own fork. You might need to create a GitHub account if you don't already have one.
2) Browse to your fork. Your fork will have a URL like https://github.com/andyfaff/scipy, except with your GitHub username in place of "andyfaff".
3) Click the big, green "Clone or download" button, and copy the ".git" URL to the clipboard. The URL will be the same as your fork's url, except it will end in ".git".
4) Create a folder for the SciPy source code in a convenient place on your computer. Navigate to it in the terminal window.
5) Enter the command `git clone` followed by your fork's .git URL. Note that this creates in the terminal's working directory a `scipy` folder containing the SciPy source code. This assumes that you have a `git` command line client that is available on your PATH, you can follow these [instructions to install a git client](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

## Starting Docker
Instructions for getting started with Docker can be found [here](https://docs.docker.com/get-started/). 

1) Start up the Docker program.
2) Type `docker info` in your terminal window, you should see something like:
```
docker info

Containers: 0
 Running: 0
 Paused: 0
 Stopped: 0
Images: 0
Server Version: 17.12.0-ce
Storage Driver: overlay2
...
```

3) In a terminal window change the directory (using the `cd` command) to the folder that contains the SciPy git repository.
4) Start up the Docker container with the following command:
```
docker run -it -v scipy:/home/scipy scipy:wip /bin/bash
```
This command starts (`run`) an interactive (`-it`) Docker container named `wip` from the `scipy` [Docker Hub repository](). When the Docker container starts the the `scipy` directory from the current directory of the host is made available in the container as `/home/scipy`. The changes you make from the container to any of the files in that directory are also visible in the host, and vice-versa.