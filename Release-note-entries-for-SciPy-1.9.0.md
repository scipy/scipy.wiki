*This file contains release note entries for the SciPy 1.9.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.9.0 Release Notes

*Note: Scipy 1.9.0 has not been released yet*

SciPy 1.9.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.9.x branch, and on adding new features on the master branch.

This release requires Python 3.8+ and NumPy 1.18.5 or greater.

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.

Highlights of this release
--------------------------

New features
------------

### scipy.cluster improvements

### scipy.constants improvements

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

### scipy.interpolate improvements

### scipy.io improvements

### scipy.linalg improvements

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
- Add a `full_output` parameter to `scipy.optimize.curve_fit` to output additional solution information. 

### scipy.signal improvements
- The new window function `scipy.signal.windows.kaiser_bessel_derived` was added to compute the Kaiser-Bessel derived window.

### scipy.sparse improvements
- Add a `copy` parameter to `scipy.sparce.csgraph.laplacian`. Using inplace computation with `copy=False` reduces the memory footprint.

### scipy.spatial improvements

### scipy.special improvements

### scipy.stats improvements

- Several SciPy.stats functions support new ``axis`` (integer or tuple of integers) and ``nan_policy`` ('raise', 'omit', or 'propagate') arguments. These functions also support masked arrays as inputs, even if they do not have a ``scipy.stats.mstats`` counterpart. Edge cases for multidimensional arrays, such as when axis-slices have no unmasked elements or entire inputs are of size zero, are handled consistently. Documentation for all these standard features is available here (to be linked).

- Add a `weight` parameter to `scipy.stats.hmean`.

Deprecated features
-------------------



Backwards incompatible changes
------------------------------

- Several SciPy.stats functions now convert ``np.matrix`` to ``np.ndarray``s before the calculation is performed. In this case, the output will be a scalar or ``np.ndarray`` of appropriate shape rather than a 2D ``np.matrix``. Similarly, while masked elements of masked arrays are still ignored, the output will be a scalar or ``np.ndarray`` rather than a masked array with ``mask=False``.

Other changes
-------------

