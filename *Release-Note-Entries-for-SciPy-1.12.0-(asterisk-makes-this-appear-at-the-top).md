*This file contains release note entries for the SciPy 1.11.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.12.0 Release Notes

*Note: Scipy 1.12.0 has not been released yet*

SciPy 1.12.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.10.x branch, and on adding new features on the master branch.

This release requires Python 3.X+ and NumPy 1.X.X or greater.

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.

Highlights of this release
--------------------------

New features
------------

### scipy.cluster improvements

### scipy.constants improvements

### scipy.datasets introduction

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

### scipy.interpolate improvements

### scipy.io improvements

### scipy.linalg improvements

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
- `scipy.optimize.nnls` is rewritten in Python and now implements the, so-called, ``fnnls`` or fast nnls.
- The result object of `scipy.optimize.root` and `scipy.optimize.root_scalar` now reports the method used.
- The callback method of `scipy.optimize.differential_evolution` can now be passed more detailed information via the `intermediate_results` keyword parameter.

### scipy.signal improvements

### scipy.sparse improvements
- Sparse.linalg iterative solvers `sparse.linalg.cg`, `sparse.linalg.cgs`, `sparse.linalg.bicg`, `sparse.linalg.bicgstab`, `sparse.linalg.gmres`, and `sparse.linalg.qmr` are rewritten in Python.

### scipy.spatial improvements
- Two new methods were implemented for `spatial.transform.Rotation`: `__pow__` to raise a rotation to integer or fractional power and `approx_equal` to check if two rotations are approximately equal.
- The method `Rotation.align_vectors` was extended to solve a constrained alignment problem where two vectors are required to be aligned precisely. Also when given a single pair of vectors, the algorithm now returns the rotation with minimal magnitude, which can be considered as a minor backward incompatible change.
- A new representation for `spatial.transform.Rotation` called Davenport angles is available through `from_davenport` and `as_davenport` methods.

### scipy.special improvements
- Added `scipy.special.stirling2` for computation of Stirling numbers of the second kind. Both exact calculation and an asymptotic approximation (the default) are supported via `exact=True` and `exact=False` (the default) respectively.   

### scipy.stats improvements (REMOVE BEFORE RELEASE: last updated 9/10/2023)
- Added `scipy.stats.quantile_test`, a nonparametric test of whether a hypothesized value is the quantile associated with a specified probability. The `confidence_interval` method of the result object gives a confidence interval of the quantile.
- `scipy.stats.wasserstein_distance` now computes the Wasserstein distance in the multidimensional case.
- `scipy.stats.sampling.FastGeneratorInversion` provides a convenient interface to fast random sampling via numerical inversion of distribution CDFs.
- `scipy.stats.geometric_discrepancy` adds geometric/topological discrepancy metrics for random samples.
- `scipy.stats.multivariate_normal` now has a ``fit`` method for fitting distribution parameters to data via maximum likelihood estimation.
- `scipy.stats.bws_test` performs the Baumgartner-Weiss-Schindler test of whether two-samples were drawn from the same distribution.
- `scipy.stats.jf_skew_t` implements the Jones and Faddy skew-t distribution.
- `scipy.stats.anderson_ksamp` now supports a permutation version of the test using the ``method`` parameter.
- `scipy.stats.halcauchy.fit`, `scipy.stats.halflogistic.fit`, `scipy.stats.halfnorm.fit` are faster and more accurate.
- `scipy.stats.beta.entropy` accuracy has been improved for extreme values of distribution parameters.
- The accuracy of ``sf`` and/or ``isf`` methods have been improved for several distributions: `scipy.stats.burr`, `scipy.stats.hypsecant`, `scipy.stats.kappa3`, `scipy.stats.loglaplace`, `scipy.stats.lognorm`, `scipy.stats.lomax`, and `scipy.stats.pareto`.



Deprecated features
-------------------
- `scipy.signal.cmplx_sort` has been deprecated and will be removed in SciPy 1.14. A replacement you can use is provided in the deprecation message.
- Values the the argument ``initial`` of `scipy.integrate.cumulative_trapezoid` other than 0 and None are now deprecated.
- `scipy.stats.rvs_ratio_uniforms` is deprecated in favour of `scipy.stats.sampling.RatioUniforms`.
- `scipy.integrate.quadrature` and `scipy.integrate.romberg` have been deprecated due to accuracy issues and interface shortcomings. They will be removed in SciPy 1.14. Please use `scipy.integrate.quad`, instead.
- Coinciding with upcoming changes to function signatures (e.g. removal of a deprecated keyword), we are deprecating positional use of keyword arguments for the affected functions, which will raise an error starting with SciPy 1.14. In some cases, this has delayed the originally announced removal date, to give time to respond to the second part of the deprecation. Affected functions are:
  - `linalg.{eigh, eigvalsh, pinv}`
  - `integrate.simpson``
  - ``signal.{firls, firwin, firwin2, remez}``
  - ``sparse.linalg.{bicg, bicgstab, cg, cgs, gcrotmk, gmres, lgmres, minres, qmr, tfqmr}``
  - `special.comb`
  - `stats.kendalltau`

Expired deprecations
--------------------
There is an ongoing effort to follow through on long-standing deprecations. The following previously deprecated features are affected:

- The ``centered`` keywords of `stats.qmc.LatinHypercube` has been removed. Use ``scrambled=False`` instead of ``centered=True``.


Backwards incompatible changes
------------------------------


Other changes
-------------
