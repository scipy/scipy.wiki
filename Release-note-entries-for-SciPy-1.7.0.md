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
- The documentation design was updated to uses PyData-Sphinx theme as other NumFOCUS packages like NumPy.


New features
------------

### scipy.cluster improvements

Add an optional argument `seed` for `kmeans` and `kmeans2` to set random generator and random state.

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

Add `bounds` to `scipy.optimize.optimize._minimize_neldermead`.

`trustregion` methods `trust-krylov`, `dogleg` and `trust-ncg` can now estimate `hess` by finite difference using one of `["2-point", "3-point", "cs"]`.

`halton` was added as a `sampling_method` in `scipy.optimize.shgo`. `sobol` was fixed and is now using `scipy.stats.qmc.Sobol`.

`halton` and `sobol` were added as `init` methods in `scipy.optimize.differential_evolution`.

### scipy.signal improvements

`get_window` supports `general_cosine` and `general_hamming` window functions.

### scipy.sparse improvements

### scipy.spatial improvements

`distance.cdist` and `distance.pdist` performance has greatly improved for certain weighted metrics. Namely: `minkowski`, `euclidean`, `chebyshev` and `cityblock`.

The parameter `seed` was added to `scipy.spatial.vq.kmeans` and `scipy.spatial.vq.kmeans2`.

The parameters `axis` and `keepdims` where added to `scipy.spatial.distance.jensenshannon`.

### scipy.special improvements

Wright's generalized Bessel function for positive arguments was added as `scipy.special.wright_bessel`.


### scipy.stats improvements

An option `permutation`, has been added in `scipy.stats.ttest_ind` to perform permutation t-tests.

New distributions have been added to `scipy.stats`:
* The skew Cauchy probability distribution has been implemented as `scipy.stats.skewcauchy`.
* The Zipfian probability distribution has been implemented as `scipy.stats.zipfian`.
* The new distributions `nchypergeom_fisher` and `nchypergeom_wallenius` implement
  the Fisher and Wallenius versions of the noncentral hypergeometric distribution,
  respectively.

The `cosine` distribution has added ufuncs for `ppf`, `cdf`, `sf`, and `isf` methods including 
numerical precision improvements at the edges of the support of the distribution.

The function `scipy.stats.mannwhitenyu` has been rewritten. There are two changes
to default behavior:
- For years, use of the default `alternative=None` was deprecated; explicit `alternative`
  specification was required. Use of the new default value of `alternative`, "two-sided",
  is now permitted.
- Previously, all p-values were based on an asymptotic approximation. Now, for small samples
  without ties, the p-values returned are exact by default.

The new `axis` parameter of `scipy.stats.mannwhitenyu` allows vectorized computation of the 
test statistic and p-values along a given axis of the provided samples. 
The new parameter `method` enables control over the method used for p-value calculation 
("auto", "exact", or "asymptotic"). Note that the exact calculation is based on the null 
distribution of the statistic derived *without* ties. 

The new function `scipy.stats.binomtest` replaces `scipy.stats.binom_test`.  The new
function returns an object that allows confidence intervals for the estimated
proportion to be computed. Also, performance was improved from O(n) to O(log(n)) 
by using binary search. 

The new function `scipy.stats.contingency.crosstab` computes a contingency table (i.e.
a table of counts of unique entries) for the given data.

The new function `scipy.stats.contingency.association` computes several measures
of association for a contingency table: Pearsons contingency coefficient, Cramer's V,
and Tschuprow's T.

The Alexander-Govern test is implemented in the new function `scipy.stats.alexandergovern`.

The new function `scipy.stats.barnard_exact` performs Barnard exact test for 2x2 contingency tables.

The new function `scipy.stats.differential_entropy` calculates the differential entropy using
five `method`: `{'vasicek', 'van es', 'ebrahimi', 'correa', 'auto'}`.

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

This new module provides Quasi-Monte Carlo (QMC) generators and associated helper functions.

It provides a generic class `scipy.stats.qmc.QMCEngine` which defines a QMC engine/sampler. An engine is state aware: it can be continued, advanced and reseted. 3 base samplers are available:

* `scipy.stats.qmc.Sobol` the well known Sobol' low discrepancy sequence. Several warnings have been added to guide the user into properly
  using this sampler. The sequence is scrambled by default.
* `scipy.stats.qmc.Halton`: Halton low discrepancy sequence. The sequence is scrambled by default.
* `scipy.stats.qmc.LatinHypercube`: plain LHS design.

And 2 special samplers are available:

* `scipy.stats.qmc.MultinomialQMC`: sampling from a multinomial distribution using any of the base `scipy.stats.qmc.QMCEngine`.
* `scipy.stats.qmc.MultivariateNormalQMC`: sampling from a multivariate Normal using any of the base `scipy.stats.qmc.QMCEngine`.

The module also provide the following helpers:

* `scipy.stats.qmc.discrepancy`: assess the quality of a set of points in terms of space coverage.
* `scipy.stats.qmc.update_discrepancy`: can be used in an optimization loop to construct a good set of points.
* `scipy.stats.qmc.scale`: easily scale a set of points from (to) the unit interval to (from) a given range.

Deprecated features
-------------------

### scipy.linalg deprecations

* `scipy.linalg.pinv2` is deprecated and its functionality is completely subsumed into `scipy.linalg.pinv`
* Both `rcond`, `cond` keywords of `scipy.linalg.pinv` and `scipy.linalg.pinvh` were not working and now are deprecated. They are now replaced with functioning `atol` and `rtol` keywords with clear usage.

### scipy.spatial deprecations
* `scipy.spatial.distance` metrics expect 1d input vectors but will call `np.squeeze` on their inputs to accept any extra length-1 dimensions. That behaviour is now deprecated.


Backwards incompatible changes
------------------------------

Other changes
-------------
There are two changes to the default behavior of `scipy.stats.mannwhitenyu`:
- For years, use of the default `alternative=None` was deprecated; explicit `alternative`
  specification was required. Use of the new default value of `alternative`, "two-sided",
  is now permitted.
- Previously, all p-values were based on an asymptotic approximation. Now, for small samples
  without ties, the p-values returned are exact by default.