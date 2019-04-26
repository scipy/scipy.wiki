*This file contains release note entries for the SciPy 1.3 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in Markdown syntax. For literal text and routine names etc., use single backticks `like this` --- for parts where you want source code link, write the fully qualified name e.g. `scipy.sparse.linalg`*

----

# SciPy 1.3.0 Release Notes

*Note: Scipy 1.3.0 has not been released yet*

SciPy 1.3.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.3.x branch, and on adding new features on the master branch.

This release requires Python >=3.5 and NumPy >=1.13.3 (NumPy >= 1.14.5
for Python >= 3.7).

For running on PyPy, PyPy3 6.0+ and NumPy >=1.15.0 are required.


New features
------------

### scipy.cluster improvements

### scipy.integrate improvements

### scipy.interpolate improvements

New class `CubicHermiteSpline` is introduced. It is a piecewise-cubic interpolator which matches observed values and first derivatives. Existing cubic interpolators `CubicSpline`, `PchipInterpolator` and `Akima1DInterpolator` were made subclasses of `CubicHermiteSpline`.

### scipy.io improvements

`scipy.io.arff.loadarff` now supports relational attributes.

### scipy.linalg improvements

Added wrappers for `?syconv` routines, which convert a symmetric matrix given by a triangular matrix factorization into two matrices and vice versa.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements

The `scipy.optimize.brute` minimizer obtained a new keyword ``workers``, which can be used to parallelize computation.

A Cython API for bounded scalar-function root-finders in `scipy.optimize` is available in a new module `scipy.optimize.cython_optimize` via ``cimport``. The Cython optimize zeros API can be used with ``nogil`` and ``prange`` to loop over an array of function arguments to solve for an array of roots more quickly than with pure Python.

`'interior-point'` is now the default method for `linprog`, and `'interior-point'` now uses SuiteSparse for sparse problems when the required scikits (scikit-umfpack and scikit-sparse) are available. On benchmark problems (#10026), execution time reductions by factors of 2-3 were typical. Also, a new `method='revised simplex'` has been added. It is not as fast or robust as `method='interior-point'`, but it is a faster, more robust, and equally accurate substitute for the legacy `method='simplex'`.

### scipy.signal improvements

Two additional methods of discretization are now supported by `scipy.signal.cont2discrete`: ``impulse`` and ``foh``.

``scipy.signal.firls`` now uses faster solvers.

### scipy.sparse improvements

A new optional flag was added to the ``csgraph.dijsktra`` implementation that allows users to query the shortest path to ANY of the passed in indices, as opposed to the shortest path to EVERY passed index, resulting in vastly improved performance for applications where this is desirable. 

### scipy.spatial improvements
`scipy.spatial.ConvexHull` now has a `good` attribute that can be used alongsize the ``QGn`` Qhull options to determine which external facets of a convex hull are visible from an external query point.

``scipy.spatial.cKDTree.query_ball_point`` has been modernized to use some newer Cython features, including GIL handling and exception translation. An issue with ``return_sorted=True`` and scalar queries was fixed, and a new mode named ``return_length`` was added. `return_length` only computes the length of the returned indices list instead of allocating the array every time.

### scipy.special improvements

### scipy.stats improvements

New functions ``scipy.stats.median_absolute_deviation`` and ``scipy.stats.gstd`` were added.
The ``scipy.stats.combine_pvalues`` method now supports `pearson` `tippett` and `mudholkar_george` pvalue combination methods.

The ``scipy.stats.ortho_group`` and ``scipy.stats.special_ortho_group`` ``rvs(dim)`` functions' algorithms were updated from a ``O(dim^4)`` implementation to a ``O(dim^3)`` which gives large speed improvements for ``dim>100``.

A rewrite of ``scipy.stats.pearsonr`` to use a more robust algorithm, provide meaningful exceptions and warnings on potentially pathological input, and fix at least five separate reported issues in the original implementation.

Improved the precision of `hypergeom.logcdf` and `hypergeom.logsf`.

Added exact computation for Kolmogorov-Smirnov (KS) two-sample test, replacing the previously approximate computation for the two-sided test ``stats.ks_2samp``. Also added both one-sided, two-sample KS tests, and a keyword `alternative` to ``stats.ks_2samp`` to specify which test to apply.

Deprecated features
-------------------

Backwards incompatible changes
------------------------------

### scipy.linalg changes
For ``pinv``, ``pinv2``, and ``pinvh``, the default cutoff values are changed for consistency (see the docs for the actual values). 

### scipy.stats changes
Previously, `ks_2samp(data1, data2)` would run a two-sided test and return the approximated p-value. The new signature, `ks_2samp(data1, data2, alternative="two-sided", method="auto"`, still runs the two-sided test by default but returns the exact p-value for small samples and the approximated value for large samples. `method = "asymp"` would be equivalent to the old version but `auto` is the better choice.

Other changes
-------------

Our tutorial has been expanded with a new section on global optimizers.

There has been a rework of the `stats.distributions` tutorials.

`scipy.optimize` now correctly sets the convergence flag of the result to `CONVERR`, a convergence error, for bounded scalar-function root-finders if the maximum iterations has been exceeded, `disp` is false, and `full_output` is true.

``scipy.optimize.curve_fit`` no longer fails if `xdata` and `ydata` dtypes differ; they are both now automatically cast to `float64`.

`scipy.ndimage` functions including `binary_erosion`, `binary_closing`, and `binary_dilation` now require an integer value for the number of iterations, which alleviates a number of reported issues.

Fixed normal approximation in case `zero_method == "pratt"` in ``scipy.stats.wilcoxon``.

Fixes for incorrect probabilities, broadcasting issues and thread-safety
related to `stats` distributions setting member variables inside `_argcheck()`.

``scipy.optimize.newton`` now correctly raises a `RuntimeError`, when default arguments are used, in the case that a derivative of value zero is obtained, which is a special case of failing to converge.

Authors
=======

* Lucas Roberts (rlucas7)

Issues closed for 1.3.0
------------------------

- `#9785 <https://github.com/scipy/scipy/issues/9785>`__: Abort Trap 6 in unit tests for morestats

Pull requests for 1.3.0
------------------------

- `#9798 <https://github.com/scipy/scipy/pull/9798>`__: BUG: fixes abort trap 6 error in scipy issue 9785 in unit tests
- `#9674 <https://github.com/scipy/scipy/pull/9674>`__: DOC: add dev setup description for PRs to local repo
- `#9660 <https://github.com/scipy/scipy/pull/9660/>`__: ENH: add pearson, tippett, and mudholkar-george to `combine_pvalues`