This table of contents is designed to help you quickly find the information you need about SciPy development. If you're new to this and want to start coding ASAP, you've find the right place.

- [Development Environment](#development-environment) - how to set up and maintain a development environment, including installing compilers and SciPy dependencies, creating a personal fork of the SciPy repository on GitHub, using git to manage a local repository with development branches, performing an in-place build of SciPy, and creating a virtual environment that adds this development version of SciPy to the Python path
- [Editing SciPy](#editing-scipy) - how to edit SciPy Python code, with tips on finding which module contains SciPy functionality to be edited, adding new modules to SciPy, and complying with PEP8 style standards
- [Unit tests](#unit-tests) - how to write and run unit tests for SciPy with the pytest framework
- [Documentation](#documentation) - how to write reStructuredText documentation that complies with docstring standards, build documentation locally, and view documentation built during continuous integration checks
- [Benchmarks](#benchmarks) - how to benchmark code with AirSpeed Velocity
- [Cython](#cython) - how to add fast, compiled code to SciPy

# Development Environment
- [Building from Source](http://scipy.github.io/devdocs/building/index.html) - The first thing you'll need to do is install the required software and build SciPy from source. This guide will get you there. _Note: Unfortunately, the toolchain for creating a development environment on Windows are quite fragile; we suggest starting with macOS._
- [Anaconda SciPy Dev Part I (macOS)](https://youtu.be/1rPOSNd0ULI) is a quick-start video for macOS users. It shows every step of the setup process from installing a Python distribution (Anaconda) to testing your in-place build.
- [Anaconda SciPy Dev Part II (macOS)](https://youtu.be/Faz29u5xIZc) is a highly recommended next step for making your development environment easy to work with.
 - TODO: Add quick-start page to accompany videos
- [Recommended Development Setup](http://scipy.github.io/devdocs/hacking.html#recommended-development-setup) includes some additional notes about the development setup.

# Editing SciPy
- [SciPy Development Workflow](https://docs.scipy.org/doc/numpy/dev/gitwash/development_workflow.html) lays out what to do after your development environment is set up.
- [SciPy Development Workflow](https://youtu.be/HgU01gJbzMY) is also the name of a five-minute video example of fixing a bug and submitting a pull request.
 - [PEP8 and SciPy](https://github.com/scipy/scipy/wiki/PEP8-and-SciPy) gives some tips for ensuring that your code is PEP8 compliant.
- [Working with Source Code](https://docs.scipy.org/doc/numpy/dev/gitwash/index.html) is a guide to using `git`, the distributed version-control system used to manage the changes made to SciPy code from around the world. It is written in the context of NumPy, but working with SciPy is essentially identical - just substitute the text SciPy/`scipy` wherever NumPy/`numpy` appears.
- [SciPy Structure](http://scipy.github.io/devdocs/hacking.html#scipy-structure) contains some important notes about how SciPy code is organized. 
- [SciPy API](https://docs.scipy.org/doc/scipy/reference/api.html) documents the structure of the SciPy API. If you are going to import other SciPy code, read this first.
- [NumPy Distutils - Users Guide](https://github.com/numpy/numpy/blob/master/doc/DISTUTILS.rst.txt) - Check this out before adding any new files to SciPy.
- [SciPy Developer Guide](https://docs.scipy.org/doc/scipy/reference/dev/index.html) has background information including how decisions are made and how a release is prepared.

# Unit Tests
- [NumPy/SciPy Testing Guidelines](https://github.com/numpy/numpy/blob/master/doc/TESTS.rst.txt) is the definitive guide to writing SciPy unit tests.
- [Running SciPy Tests Locally](https://github.com/scipy/scipy/wiki/Running-SciPy-Tests) documents `runtests.py`, a convenient script for building SciPy and running tests locally
- TODO: interpreting unit tests results on GitHub, and checking code coverage

# Documentation
- [numpydoc docstring guide](https://numpydoc.readthedocs.io/en/latest/format.html) contains everything you need to know about writing docstrings, which are currently rendered to produce HTML documentation using [Sphinx](http://www.sphinx-doc.org/en/master/)
- [Rendering SciPy Documentation](https://github.com/scipy/scipy/wiki/Rendering-SciPy-Documentation) - It's important to check how changes to the documentation render before merging a PR; this document explains how you can do that.

# Benchmarks
- [SciPy Benchmarks](https://github.com/scipy/scipy/tree/master/benchmarks) explains how to add benchmarks to SciPy using Airspeed Velocity

# Cython
- TODO: add information about adding Cython code and interpreting the annotation HTML