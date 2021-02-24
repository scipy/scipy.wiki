## Introduction

This is the Google Summer of Code 2021 (GSoC'21) ideas page for SciPy.  The SciPy library is one of the most widely used libraries for scientific computing with Python. It provides many user-friendly and efficient numerical routines for everything from linear algebra and numerical optimization to statistics and graph algorithms.

This page lists a number of ideas for Google Summer of Code projects for SciPy, plus gives some pointers for potential GSoC students on how to get started with contributing and putting together their application. 

### Guidelines & requirements

SciPy plans to participate in GSoC'21 under the [umbrella of Python Software Foundation](http://python-gsoc.org). 

We expect from students that they're at least comfortable with Python (intermediate level). Some projects may also require Cython or C skills. Knowing how to use Git is also important; this can be learned before the official start of GSoC if needed though.

If you have an idea of what you would like to work on (see below for ideas) and are considering participating:

1. Read the [PSF page](http://python-gsoc.org/) carefully, it contains important advice on the process.
2. Read [advice on writing a proposal](http://turnbull.sk.tsukuba.ac.jp/Blog/SPAM.txt#how-to-spam-in-detail) (written with the Mailman project in mind, but generally applicable)
3. Look at [the guidelines on how to contribute to SciPy](http://scipy.github.io/devdocs/hacking.html).
4. Make a enhancement/bugfix/documentation fix -- it does not have to be a large PR, and it does not need to be related to your proposal. Doing so before applying for the GSoC is a hard requirement for SciPy. It helps everyone you get some idea how things would work during GSoC.
5. Start writing your proposal early, post a draft to the [scipy-dev mailing list](https://www.scipy.org/scipylib/mailing-lists.html) and iterate based on the feedback you receive. This will both improve the quality of your proposal and help you find a suitable mentor.

### Contact

If you have a question *after checking all guideline pages above*, you can email the [scipy-dev mailing list](https://www.scipy.org/scipylib/mailing-lists.html).

## SciPy Project ideas

### Improve performance through use of Pythran or Cython

SciPy has long used [Cython](https://cython.org/) as a tool to improve performance of code that would be too slow as pure Python. More recently we added experimental support for [Pythran](https://github.com/serge-sans-paille/pythran), to make it easier to accelerate Python code. Furthermore we use [Airspeed Velocity](https://asv.readthedocs.io/) for performance benchmarking (see [code](https://github.com/scipy/scipy/tree/master/benchmarks) and [published results](https://pv.github.io/scipy-bench/)). This project may include:

- writing new benchmarks for functionality in SciPy,
- accelerating algorithms with Pythran or Cython,
- if the student sees opportunities to do so: improve the documentation or contributor workflow around writing and running benchmarks

Functionality in any SciPy submodule that is performance sensitive can be worked on. Modules like `scipy.stats` and `scipy.optimize` have a lot of algorithms that could be accelerated.

- Required knowledge: Python is required, experience with C/C++/Pythran/Cython or benchmarking tools is helpful but not required
- Difficulty level: easy-medium
- Potential mentors: Ralf Gommers, Serge Guelton


### Add type annotations to a submodule

NumPy 1.20 (Dec'20) was the first NumPy release with support for type annotations. This makes it possible to add type annotations to SciPy as well. Early examples include [this PR for `spatial.distance`](https://github.com/scipy/scipy/pull/13448) and [these annotations for `stats.qmc`](https://github.com/scipy/scipy/blob/master/scipy/stats/_qmc.pyi). Because type annotations are so new and SciPy wasn't designed with them in mind, this project may be more challenging than expected. The project may include:

- Writing type annotations for a submodule
- Ensuring we can test type annotations in continuous integration with Mypy
- If needed, report issues or contribute improvements to NumPy's type annotations

- Required knowledge: Python is required, experience with Mypy or knowledge of type systems is helpful but not required
- Difficulty level: medium
- Potential mentors: Ralf Gommers, Melissa Weber Mendonça


### Experiment with transitioning SciPy to a new build system

SciPy is currently built with `numpy.disutils`, which relies on `distutils` and `setuptools`. `distutils` is deprecated, and will be removed in Python 3.12 in ~2.5 years time. Transitioning from `disutils` to `setuptools` is a fair amount of work. And because that would still leave us with a very poor build system, now is a good time to explore switching to a better build system. Meson and CMake are the two obvious candidates. Benefits would include: faster/parallel builds, better support for cross-compiling, less maintenance both for SciPy's build tooling and for `numpy.distutils`. The goal of this project is to get SciPy to build with either Meson or CMake, so we can make an informed decision about switching. Activities may include:
- Making a choice about build system together with SciPy maintainers and input from the wider community (this conversation could be started before the coding period)
- Doing a small proof-of-concept with one or a couple of SciPy submodules
- Extending to more submodules, ensuring we cover different languages and code generation patterns
- Identifying and discussing solutions to issues for distributing SciPy (e.g. on PyPI and conda-forge), as well as developer workflows.

Relevant other packages are scikit-build (for CMake) and mesonpep519 (for Meson). Scikit-build is more complete than mesonpep517, which would make it less work probably. Meson on the other hand is written in Python rather than C++ and has better documentation.

This is a challenging project, which could have a major impact on SciPy if it's successful. 

- Required knowledge: Python, as well as at least some experience building C, C++, Cython or Fortran code, are required
- Difficulty level: hard
- Potential mentors: Ralf Gommers, Matti Picus



### Your own idea

The above projects are just suggestions --- it is also very good to suggest a project idea of your own if you have something in mind that you want to do. Ask people on the [mailing list](http://scipy.org/scipylib/mailing-lists.html) for suggestions in this case.

### And more...

A set of additional new feature ideas can be found on the [SciPy detailed Roadmap](http://scipy.github.io/devdocs/roadmap-detailed.html).