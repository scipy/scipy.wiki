# Participating in GSoC for Scipy

This page lists several ideas for Google Summer of Code projects within Scipy.

## Improve interpolation capabilities

Implement routines for evaluating, manipulating, and fitting B-splines and their tensor products to data. Currently, Scipy relies largely on the FITPACK Fortran library for its B-spline functionality. Using this library is not the best option for Python-based software, and reimplementing and extending the functionality set would bring additional flexibility. A start in this direction is in [gh-3174](https://github.com/scipy/scipy/pull/3174) --- however, the task is likely to be large enough to keep several people occupied.

Implement cubic regular grid interpolation schemes that does not need additional memory. Nearest-neighbor and linear schemes are implemented here: [gh-3323](https://github.com/scipy/scipy/pull/3323). `scipy.ndimage` contains similar schemes, but is restricted to uniformly spaced grids.

(Course material on B-splines: http://www.uio.no/studier/emner/matnat/ifi/INF-MAT5340/v05/undervisningsmateriale/ )

## Optimization

Implement and test Levenberg-Marquardt / trust region nonlinear least squares algorithm that supports additional features such as sparse Jacobian matrices and inequality constraints.
(This project involves a literature search for determining a suitable algorithmic approach.)

## Your own idea

The above projects are just suggestions --- it is also very good to suggest a project idea of your own if you have something in mind that you want to do. Ask people on the [mailing list](http://scipy.org/scipylib/mailing-lists.html) for suggestions in this case.

## And more...

A miscellaneous set of additional ideas can be found on the tentative [Scipy 1.0 roadmap](https://github.com/rgommers/scipy/blob/roadmap/doc/ROADMAP.rst.txt). You can help us reach this goal!

Potential candidates should to take a look at [the guidelines on how to contribute to Scipy](https://github.com/scipy/scipy/blob/master/HACKING.rst.txt). Making a small enhancement/bugfix/documentation fix/etc (does not need to be related to your proposal) to Scipy already before applying for the GSoC can help you get some idea how things would work during the GSoC.
