*This file contains release note entries for the SciPy 1.6 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in Markdown syntax. For literal text and routine names etc., use single backticks `like this` --- for parts where you want source code link, write the fully qualified name e.g. `scipy.sparse.linalg`*

----

# SciPy 1.6.0 Release Notes

*Note: Scipy 1.6.0 has not been released yet*

SciPy 1.6.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.5.x branch, and on adding new features on the master branch.

This release requires Python >=3.X and NumPy >=1.X.X (NumPy >= 1.X.X
for Python >= 3.X).

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.

Highlights of this release
--------------------------

- ndimage improvements, consistent extension modes and interpolation
- new ``optimize.linprog`` methods based on the HiGHS solver



New features
------------

### scipy.cluster improvements
`scipy.cluster.hierarchy.DisjointSet` has been added for incremental connectivity queries.

### scipy.constants improvements

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

Some renames of functions with poor names were done, with the old names retained
without being in the reference guide for backwards compatibility reasons:

- ``integrate.simps`` was renamed to ``integrate.simpson``
- ``integrate.trapz`` was renamed to ``integrate.trapezoid``
- ``integrate.cumtrapz`` was renamed to ``integrate.cumulative_trapezoid``


### scipy.interpolate improvements

### scipy.io improvements

### scipy.linalg improvements

The new function `scipy.linalg.matmul_toeplitz` uses the FFT to compute the
product of a Toeplitz matrix with another matrix.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
`scipy.optimize.quadratic_assignment` has been added for approximate solution of the quadratic assignment problem.

### scipy.signal improvements

### scipy.sparse improvements

### scipy.spatial improvements

The python implementation of `KDTree` has been dropped and `KDTree` now is now implemented in terms of `cKDTree`. You can now expect `cKDTree`-like performance by default. This also means `sys.setrecursionlimit` no longer needs to be increased for querying large trees.

### scipy.special improvements

### scipy.stats improvements

An implementation of the negative hypergeometric distribution
has been added to `scipy.stats`.  The new distribution is called
`scipy.stats.nhypergeom`.

The one-sample Cramér-von Mises test has been added as `scipy.stats.cramervonmises`.

The function `scipy.stats.kendalltau` now has an option to compute
Kendall's tau-c (also known as Stuart's tau-c).

The multivariate t distribution has been added as `scipy.stats.multivariate_t`.

``stats.trapz`` was renamed to ``stats.trapezoid``, with the former name retained as
an alias for backwards compatibility reasons.

The function `scipy.stats.linregress` now includes the standard error of the
intercept in its return value.

Deprecated features
-------------------

### scipy.spatial changes

Calling `KDTree.query` with `k=None` to find all neighbours is deprecated. Use `KDTree.query_ball_point` instead.

``distance.wminkowski`` was deprecated; use ``distance.minkowski`` and supply weights with the ``w`` keyword instead.


### scipy.special changes

### scipy.stats changes


Backwards incompatible changes
------------------------------
### scipy changes
Using `scipy.fft` as a function aliasing `numpy.fft.fft` was removed after being deprecated in SciPy 1.4.0. As a result, the `scipy.fft` submodule must be explicitly imported now, in line with other SciPy subpackages.

### scipy.linalg changes

### scipy.signal changes

* The output of ``decimate``, ``lfilter_zi``, ``lfiltic``, ``sos2tf``, and ``sosfilt_zi`` have been changed to match ``numpy.result_type`` of their inputs.
* The window function ``slepian`` was removed.  It had been deprecated since SciPy 1.1.

### scipy.special changes

### scipy.spatial changes

``cKDTree.query`` now returns 64-bit rather than 32-bit integers on Windows, making behaviour
consistent between platforms (PR gh-12673).

``transform.Rotation`` has been updated with support for Modified Rodrigues Parameters alongside the
existing rotation representations (PR gh-12667).

### scipy.stats changes

The ``frechet_l`` and ``frechet_r`` distributions were removed. They were deprecated since SciPy 1.0.


Other changes
-------------

``setup_requires`` was removed from ``setup.py``. This means that users invoking ``python setup.py install`` without having numpy already installed will now get an error, rather than having numpy installed for them via ``easy_install``. This install method was always fragile and problematic, users are encouraged to use ``pip`` when installing from source.
 
* Fixed a bug in `scipy.optimize.dual annealing` `accept_reject` calculation that caused uphill jumps to accepted less frequently.
* The time required for (un)pickling of `scipy.stats.rv_continuous`, `scipy.stats.rv_discrete`, and `scipy.stats.rv_frozen` has been significantly reduced (gh12550). Inheriting subclasses should note that `__setstate__` no longer calls `__init__` upon unpickling.