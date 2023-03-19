*This file contains release note entries for the SciPy 1.11.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.11.0 Release Notes

*Note: Scipy 1.11.0 has not been released yet*

SciPy 1.11.0 is the culmination of X months of hard work. It contains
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
- Added `scipy.integrate.qmc_quad` for quasi-Monte Carlo integration 

### scipy.interpolate improvements

### scipy.io improvements

### scipy.linalg improvements

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements

- `scipy.optimize.linprog` now passes unrecognized options directly to HiGHS

- `scipy.optimize.root_scalar` now uses Newton's method to be used without providing ``fprime`` and the second method to be used without a second guess.

- `scipy.optimize.lsq_linear` now accepts ``bounds`` arguments of type `scipy.optimize.Bounds`

- `scipy.optimize.minimize` ``method='cobyla'` now supported simple bound constraints


### scipy.signal improvements

### scipy.sparse improvements

### scipy.spatial improvements

### scipy.special improvements

### scipy.stats improvements

- Added `scipy.stats.sobol_indices`, a method to compute sensitivity indices of Sobol'.

- Added `scipy.stats.dunnett`, a function that performs Dunnett's test of the means of multiple experimental groups against the mean of a control group.

- Added `scipy.stats.ecdf` for computing the empirical CDF and complementary CDF (survival function / SF) from uncensored or right-censored data. This function is also useful for survival analysis / Kaplain-Meier estimation.

- Added Filliben's test of whether a sample was not drawn from a hypothesized distribution as ``method='Filliben'`` of `scipy.stats.goodness_of_fit`.

- Added handling of censored data to the `fit` method of univariate continuous
  distributions for fitting by maximum likelihood estimation.  A new class, `CensoredData`,
  is added to represent censored data.

- Improvements to the speed and precision of several statistical distributions.
  - `scipy.stats.halfnorm` ``cdf``
  - `scipy.stats.betaprime` ``cdf``, ``ppf``
  - `scipy.stats.johnsonsu` ``stats``, ``sf``, ``isf``
  - `scipy.stats.johnsonsb` ``sf``, ``isf``
  - `scipy.stats.vonmises` ``fit``
  - `scipy.stats.genlogistic` ``logcdf``, ``sf``, ``isf``
  - `scipy.stats.powerlognorm` ``logsf``, ``sf``, ``isf``, ``logpdf``
  - `scipy.stats.powernorm` ``sf``, ``isf``
  - `scipy.stats.t` ``entropy``
  - `scipy.stats.genhyperbolic` ``cdf`` and ``sf``
  - `scipy.stats.dgamma` ``cdf``, ``sf``, ``ppf``, and ``isf``
  - Improvements to the entropy calculation of several statistical distributions: `scipy.stats.dweibull`, `scipy.stats.gengamma`, `scipy.stats.invamma`, `scipy.stats.gamma`, `scipy.stats.beta`, `scipy.stats.chi`, `scipy.stats.chi2`, `scipy.stats.genlogistic`, `scipy.stats.truncnorm`, `scipy.stats.nakagami`, `scipy.stats.dgamma`, `scipy.stats.invgauss`, `scipy.stats.f`, 

- Added support for ``axis``, ``nan_policy``, and masked arrays to `scipy.stats.sem`, `scipy.stats.iqr`

- Added the Dirichlet multinomial distribution as `scipy.stats.dirichlet_multinomial`

Deprecated features
-------------------

- The ``full_output`` keywords of `scipy.integrate.nquad` and `scipy.integrate.quad_vec` have been deprecated and will be removed in SciPy 1.13.
- The ``scipy.linalg`` functions ``tri``, ``triu`` & ``tril`` are deprecated and will be removed in SciPy v.1.13. Users are recommended to use the NumPy versions of these functions with identical names. 

Expired deprecations
--------------------
There is an ongoing effort to follow through on long-standing deprecations. The following previously deprecated features are affected:

- The ``n`` keyword has been removed from `scipy.stats.moment`.
- The ``alpha`` keyword has been removed from `scipy.stats.interval`.
- The misspelt ``gilbrat`` distribution has been removed (use `scipy.stats.gibrat`).
- The deprecated spelling of the ``kulsinski`` distance metric has been removed (use `scipy.spatial.distance.kulczynski1`).
- The ``vertices`` keyword of `scipy.spatial.Delauney.qhull` has been removed (use ``simplices``).
- The ``residual`` property of `scipy.sparse.csgraph.maximum_flow` has been removed (use ``flow``).
- The ``extradoc`` keyword of `scipy.stats.rv_continuous`, `scipy.stats.rv_discrete` and `scipy.stats.rv_sample` has been removed.
- The ``sym_pos`` keyword of `scipy.linalg.solve` has been removed.
- The `scipy.optimize.minimize` function now raises an error for ``x0`` with ``x0.ndim > 1``.
- In `scipy.stats.mode`, the default value of ``keepdims`` is now False.
- Support for non-numeric input has been removed from `scipy.stats.mode`

Backwards incompatible changes
------------------------------

- The default for the ``legacy`` keyword of `scipy.special.comb` has changed from ``True`` to ``False``, as announced since its introduction.

Other changes
-------------
