*This file contains release note entries for the SciPy 1.7 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in Markdown syntax. For literal text and routine names etc., use single backticks `like this` --- for parts where you want source code link, write the fully qualified name e.g. `scipy.sparse.linalg`*

----

# SciPy 1.7.0 Release Notes

*Note: Scipy 1.7.0 has not been released yet*

SciPy 1.7.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.6.x branch, and on adding new features on the master branch.

This release requires Python >=3.X and NumPy >=1.X.X (NumPy >= 1.X.X
for Python >= 3.X).

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.

Highlights of this release
--------------------------

- A new submodule for quasi-Monte Carlo, `scipy.stats.qmc`, was added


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

### scipy.signal improvements

### scipy.sparse improvements

### scipy.spatial improvements

### scipy.special improvements

### scipy.stats improvements

An option `permutation`, has been added in `scipy.stats.ttest_ind` to perform permutation t-tests.

The skew Cauchy probability distribution has been implemented as `scipy.stats.skewcauchy`.

The new function `scipy.stats.binomtest` replaces `scipy.stats.binom_test`.  The new
function returns an object that allows confidence intervals for the estimated
proportion to be computed.

The new function `scipy.stats.contingency.crosstab` computes a contingency table (i.e.
a table of counts of unique entries) for the given data.

The new function `scipy.stats.contingency.association` computes several measures
of association for a contingency table: Pearsons contingency coefficient, Cramer's V,
and Tschuprow's T.

The new function `scipy.stats.page_trend_test` performs Page's test for ordered
alternatives.

The new function `scipy.stats.somersd` computes Somers' D, a measure of ordinal
association between two variables.

The parameter `nan_policy` was added to `scipy.stats.zmap` to provide options for
handling the occurrence of `nan` in the input data.

The parameter `ddof` was added to `scipy.stats.variation` and `scipy.stats.mstats.variation`.

The parameter `weights` was added to `scipy.stats.gmean`.

An option to fit the distribution to data by the method of moments has been
added to the `fit` method of the univariate continuous distributions.

We gratefully acknowledge the Chan-Zuckerberg Initiative Essential Open Source Software for Science program for supporting many of these improvements to `scipy.stats`.

#### A new scipy.stats.qmc module for quasi-Monte Carlo

TODO


Deprecated features
-------------------


Backwards incompatible changes
------------------------------

Other changes
-------------
