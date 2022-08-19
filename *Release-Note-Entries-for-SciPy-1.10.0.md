*This file contains release note entries for the SciPy 1.10.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.10.0 Release Notes

*Note: Scipy 1.10.0 has not been released yet*

SciPy 1.10.0 is the culmination of X months of hard work. It contains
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

- A new dedicated datasets submodule moving all the dataset methods from `scipy.misc` has been added.
- Added `scipy.datasets.face`
- Added `scipy.datasets.ascent`
- Added `scipy.datasets.electrocardiogram`
- The submodule is based on [Pooch](https://www.fatiando.org/pooch/latest/) (an optional dependency for SciPy),
a Python package to simplify fetching data files. This move will facilitate SciPy to cut the sdist/wheel
in size by decoupling the data files and moving them out of the SciPy repository, hosting them externally and
downloading them when requested. After downloading the datasets once, the files are cached to avoid
network dependence and repeated usage.


### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

### scipy.interpolate improvements
- `scipy.interpolate.interpn` now supports tensor-product interpolation methods (`slinear`, `cubic`, `quintic` and `pchip`)
- Tensor-product interpolation methods (`slinear`, `cubic`, `quintic` and `pchip`) in `scipy.interpolate.interpn` and
`scipy.interpolate.RegularGridInterpolator` now allow `values` with trailing dimensions.

### scipy.io improvements

### scipy.linalg improvements

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
- `scipy.optimize.brute` now coerces non-iterable/single-value `args` into a tuple.

### scipy.signal improvements
- The new window function `scipy.signal.windows.lanczos` was added to compute a Lanczos window also known as a sinc window.

### scipy.sparse improvements

### scipy.spatial improvements

### scipy.special improvements

### scipy.stats improvements
- Improved the ``fit`` method of `scipy.stats.gumbel_r` and `scipy.stats.gumbel_l`: analytical maximum likelihood estimates have been extended to the cases in which location or scale are fixed by the user.
- Statistical test functions that previously returned plain tuples now return bunches, allowing attributes to be accessed by name. The `scipy.stats` functions `combine_pvalues`, `fisher_exact`, `chi2_contingency`, `median_test` and `mood` have been updated.
- Improved the performance of `scipy.stats.cramervonmises_2samp` and `scipy.stats.ks_2samp` with ``method='exact'``.
- Added the Poisson means test ("E-test") as `scipy.stats.poisson_means_test`.
- Drawing multiple samples from `stats.ortho_group`, `stats.special_ortho_group`, and `stats.unitary_group` is faster.
- Improved the accuracy of the ``logpdf`` method of `scipy.stats.vonmises` and the ``isf`` method of `scipy.stats.levy`
- The ``rvs`` method of `scipy.stats.vonmises` now wraps to the interval ``[-np.pi, np.pi]``
- Improved the performance of `stats.hdquantile_sd`
- Added ``axis``, ``nan_policy``, and masked array support to `stats.jarque_bera`
- Improved `scipy.stats.bootstrap`: now the bootstrap distribution is returned in the result object, and the result object can be passed into the function to add additional resamples or change the confidence interval level and type.
- Added `scipy.stats.directionalmean` to compute the mean of a directional sample.
- Added the truncated Pareto distribution as `scipy.stats.truncpareto`.
- Added a tie correction to `scipy.stats.mood`.
- Added a parameter ``optimization`` to all `scipy.stats.qmc.QMCEngine` subclasses to improve characteristics of the quasi-random variates
- Improved the robustness of `scipy.stats.studentized_range` for large ``df`` by adding an infinite degree-of-freedom approximation
- `scipy.stats.bootstrap`, `scipy.stats.permutation_test`, and `scipy.stats.monte_carlo_test` now automatically detect whether the provided ``statistic`` is vectorized, so passing the ``vectorized`` argument explicitly is no longer required to take advantage of vectorized statistics.
- Added the ``nan_policy`` optional argument to `stats.rankdata`. 
- Added a parameter ``lower_limit`` to `stats.multivariate_normal`. It allows to change the default integration limit from -inf to the desired value.





Deprecated features
-------------------

Expired deprecations
--------------------
There is an ongoing effort to follow through on long-standing deprecations. The following previously deprecated features are affected:

- Removed ``cond`` & ``rcond`` kwargs in ``linalg.pinv``
- Removed wrappers ``scipy.linalg.blas.{clapack, flapack}``

Backwards incompatible changes
------------------------------

Other changes
-------------
- `scipy.stats.bootstrap`, `scipy.stats.permutation_test`, and `scipy.stats.monte_carlo_test` now automatically detect whether the provided ``statistic`` is vectorized by looking for an ``axis`` parameter in the signature of ``statistic``. If an ``axis`` parameter is present in ``statistic`` but should not be relied on for vectorized calls, users must pass option ``vectorized==False`` explicitly.