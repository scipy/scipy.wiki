## Introduction

This is the Google Summer of Code 2018 (GSoC'18) ideas page for SciPy.  The SciPy library is one of the core packages that make up the SciPy stack for scientific computing with Python. It provides many user-friendly and efficient numerical routines such as routines for numerical integration and optimization.

This page lists a number of ideas for Google Summer of Code projects for SciPy, plus gives some pointers for potential GSoC students on how to get started with contributing and putting together their application. 

### Guidelines & requirements

SciPy will participate in GSoC'18 under the [umbrella of Python Software Foundation](http://python-gsoc.org).  Please read that page carefully, it contains important advice on the process.

Also read [advice on writing a proposal](http://turnbull.sk.tsukuba.ac.jp/Blog/SPAM.txt#how-to-spam-in-detail) (written with the Mailman project in mind, but generally applicable)

We expect from students that they're at least comfortable with Python (intermediate level). Some projects may also require Cython or C skills. Knowing how to use Git is also important; this can be learned before the official start of GSoC if needed though.

### Getting started on SciPy

Potential candidates should to take a look at [the guidelines on how to contribute to Scipy](http://scipy.github.io/devdocs/hacking.html). Making a small enhancement/bugfix/documentation fix/etc (does not need to be related to your proposal) to Scipy before applying for the GSoC is a hard requirement; it can help you get some idea how things will work during GSoC. 

Start on your proposal early, post a draft to the mailing list and iterate based on the feedback you receive. This will not only improve the quality of your proposal, but also help you find a suitable mentor.


## SciPy Project ideas

### Enhance the Randomized Numerical Linear Algebra functionality

In SciPy 1.0 a first randomized linear algebra method was added, namely CountMin Sketch (`clarkson_woodruff_transformation`) for reducing the dimensionality of a vector space to an embedded space.

Other widely used methods for subspace embedding (like the Johnson-Lindenstrauss) can be added, as well as algorithms that build on top of those subspace embedding methods for least squares regression or low rank approximation.

- Required knowledge: Python, linear algebra
- Difficulty level: medium
- Potential mentors: Ralf Gommers


### Your own idea

The above projects are just suggestions --- it is also very good to suggest a project idea of your own if you have something in mind that you want to do. Ask people on the [mailing list](http://scipy.org/scipylib/mailing-lists.html) for suggestions in this case.


### And more...

A set of additional new feature ideas can be found on the [Scipy Roadmap](http://scipy.github.io/devdocs/roadmap.html).

