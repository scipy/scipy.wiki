*This file contains release note entries for the SciPy 1.5 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in Markdown syntax. For literal text and routine names etc., use single backticks `like this` --- for parts where you want source code link, write the fully qualified name e.g. `scipy.sparse.linalg`*

----

# SciPy 1.5.0 Release Notes

*Note: Scipy 1.5.0 has not been released yet*

SciPy 1.5.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.5.x branch, and on adding new features on the master branch.

This release requires Python >=3.5 and NumPy >=1.X.X (NumPy >= 1.X.X
for Python >= 3.X).

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.


New features
------------

### scipy.cluster improvements
* Initialization of `scipy.cluster.vq.kmeans2` using `minit="++"` had a quadratic complexity in the
number of samples. It has been improved, resolving in a now much faster, with quasi-linear complexity, initialization.

### scipy.constants improvements

### scipy.fft improvements

A new keyword-only argument `plan` is added to all FFT functions in this module. It is reserved for passing in a precomputed plan provided by downstream FFT vendors, and it is currently not used in SciPy.

### scipy.fftpack improvements

### scipy.integrate improvements

### scipy.interpolate improvements

### scipy.io improvements

* `scipy.io.wavfile` error messages are more explicit about what's wrong, and extraneous bytes at the ends of files are ignored instead of raising an error when the data has successfully been read.
* `scipy.io.loadmat` gained a `simplify_cells` parameter, which if set to `True` simplifies the structure of the return value if the .mat file contains cell arrays.

### scipy.linalg improvements

* `scipy.linalg.eigh` has been renewed. Now various LAPACK drivers can be selected at will and also subset of eigenvalues can be requested via `subset_by_value` keyword. Another keyword `subset_by_index` is introduced. Keywords `turbo` and `eigvals` are deprecated.
* Similarly, standard and generalized Hermitian eigenvalue LAPACK routines `?<sy/he>evx` are added and existing ones now have full `_lwork` counterparts.
* Wrappers for the following LAPACK routines have been added to `scipy.linalg.lapack`:
   * `?getc2`: computes the LU factorization of a general matrix with complete pivoting
   * `?gesc2`: solves a linear system given an LU factorization from `?getc2`
   * `?gejsv`: computes the singular value decomposition of a general matrix with higher accuracy calculation of tiny singular values and their corresponding singular vectors
   * `?geqrfp`: computes the QR factorization of a general matrix with non-negative elements on the diagonal of R
   * `?gtsvx`: solves a linear system with general tridiagonal matrix
   * `?gttrf`: computes the LU factorization of a tridiagonal matrix
   * `?gttrs`: solves a linear system given an LU factorization from `?gttrf`
   * `?ptsvx`: solves a linear system with symmetric positive definite tridiagonal matrix
   * `?pttrf`: computes the LU factorization of a symmetric positive definite tridiagonal matrix
   * `?pttrs`: solves a linear system given an LU factorization from `?pttrf`
   * `?pteqr`: computes the eigenvectors and eigenvalues of a positive definite tridiagonal matrix
   * `?tbtrs`: solves a linear system with a triangular banded matrix
   * `?csd`: computes the Cosine Sine decomposition of an orthogonal/unitary matrix 
* Generalized QR factorization routines (`?geqrf`) now have full `_lwork` counterparts. 
* `scipy.linalg.cossin` Cosine Sine decomposition of unitary matrices has been added.  
* The function `scipy.linalg.khatri_rao`, which computes the Khatri-Rao product, was added.
* The new function `scipy.linalg.convolution_matrix` constructs the Toeplitz matrix
  representing one-dimensional convolution.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
* The finite difference numerical differentiation used in various `minimize` methods that use gradients has several new features:
   1. 2-point, 3-point, or complex step finite differences can be used. Previously only a 2-step finite difference was available.
   2. There is now the possibility to use a relative step size, previously only an absolute step size was available.
   3. If the `minimize` method uses bounds the numerical differentiation strictly obeys those limits.
   4. The numerical differentiation machinery now makes use of a simple cache, which in some cases can reduce the number of function evaluations.
* There have been several improvements to `scipy.optimize.linprog`:
   * The `linprog` benchmark suite has been expanded considerably.
   * `linprog`'s dense pivot-based redundancy removal routine and sparse presolve are faster
   * When `scikit-sparse` is available, solving sparse problems with `method='interior-point'` is faster
* The caching of values when optimizing a function returning both value and gradient together has been improved, avoiding repeated function evaluations when using a `HessianApproximation` such as `BFGS`.
* `differential_evolution` can now use the modern `np.random.Generator` as well as the legacy `np.random.RandomState` as a seed.

### scipy.signal improvements

* A new optional argument `include_nyquist` is added to `freqz` functions in this module. It is used for including the last frequency (Nyquist frequency).
* `scipy.signal.find_peaks_cwt` now accepts a `window_size` parameter for the size of the window used to calculate the noise floor.

### scipy.sparse improvements
* Outer indexing is now faster when using a 2d column vector to select column indices.
* `scipy.sparse.lil.tocsr` is up to 10x faster

### scipy.spatial improvements

* `scipy.spatial.geometric_slerp` has been added to enable geometric spherical linear interpolation on an n-sphere
* `scipy.spatial.SphericalVoronoi` now supports calculation of region areas in 2D and 3D cases

### scipy.special improvements
* The inverse error function and complimentary inverse error function now provide a Cython interface and are now accessible as ``scipy.special.cython_special.erfinv`` and ``scipy.special.cython_special.erfcinv`` respectively.
* ``scipy.special.log_softmax`` has been added to calculate the logarithm of softmax function. It provides better accuracy than ``log(scipy.special.softmax(x))`` for inputs that make softmax saturate.

### scipy.stats improvements
* The function for generating random samples in `scipy.stats.dlaplace` has been improved. The new function generates random samples by calculating the difference between two independent and identically distributed geometric distributions. This new function is approximately twice as fast as the previous (default) function which generated samples by inverting the CDF. This new function also uses less memory than the previous function. For one sample, the new function uses ~25% less memory; for one million samples, it uses ~40% less memory; for ten million samples, it uses ~60% less memory.
* `scipy.stats` functions that accept a seed for reproducible calculations using random number generation (e.g. random variates from distributions) can now use the modern `np.random.Generator` as well as the legacy `np.random.RandomState` as a seed.
* The `axis` parameter was added to `scipy.stats.rankdata`.  This allows slices of an array along the given axis to be ranked independently.
* The `axis` parameter was added to `scipy.stats.f_oneway`, allowing it compute multiple one-way ANOVA tests for data stored in n-dimensional arrays.
* The PDF and CDF methods for `stats.geninvgauss` are now significant faster as the numerical integration to calculate the CDF uses a Cython based `LowLevelCallable`.
* Moments of the normal distribution (`scipy.stats.norm`) are now calculated using analytical formulas instead of numerical integration for greater speed and accuracy
* Moments and entropy trapezoidal distribution (`scipy.stats.trapz`) are now calculated using analytical formulas instead of numerical integration for greater speed and accuracy
* Methods of the truncated normal distribution (`scipy.stats.truncnorm`), especially `_rvs`, are significantly faster after a complete rewrite.
* Generation of random variates is now thread safe for all SciPy distributions.  3rd-party distributions may need to modify the signature of the `_rvs()` method to conform to `_rvs(self, ..., size=None, random_state=None)`.  (A one-time VisibleDeprecationWarning is emitted when using non-conformant distributions.)
* The Kolmogorov-Smirnov two-sided test statistic distribution (`scipy.stats.kstwo`) was added.  Calculates the distribution of the K-S two-sided statistic `D_n` for a sample of size n, using a mixture of exact and asymptotic algorithms.
* `scipy.stats.kstest(rvs, cdf,...)` now handles both one-sample and two-sample testing. The one-sample variation uses `scipy.stats.ksone` (or `scipy.stats.kstwo` with back off to `scipy.stats.kstwobign`) to calculate the p-value. The two-sample variation, invoked if `cdf` is array_like, uses an algorithm described by Hodges to compute the probability directly, only backing off to `scipy.stats.kstwo` in case of overflow.  The result in both cases is more accurate p-values, especially for two-sample testing with smaller (or quite different) sizes.
* The new function `median_abs_deviation` replaces the deprecated `median_absolute_deviation`.
* The `wilcoxon` function now computes the p-value for Wilcoxon's signed rank test using the exact
  distribution for inputs up to length 25.  The function has a new `mode` parameter to specify how
  the p-value is to be computed.  The default is "auto", which uses the exact distribution
  for inputs up to length 25 and the normal approximation for larger inputs.


Deprecated features
-------------------

### scipy.special changes

The `bdtr`, `bdtrc`, and `bdtri` functions are deprecating non-negative non-integral `n` arguments. With this release `n>0` is still supported for arbitrary `n`. However, a deprecation warning is emitted notifying that non-integral `n` will not be supported with SciPy `1.7.0` release. 

### scipy.stats changes

* The function `median_absolute_deviation` is deprecated.  Use `median_abs_deviation`
  instead.
* The use of the string ``"raw"`` with the ``scale`` parameter of `iqr` is deprecated.
  Use ``scale=1`` instead.

Backwards incompatible changes
------------------------------

### scipy.linalg changes

* The output signatures of `?syevr`, `?heevr` have been changed from `w, v, info` to `w, v, m, isuppz, info`
* The order of output arguments `w`, `v` of `<sy/he>{gv, gvd, gvx}` is swapped.

### scipy.signal changes

* The output length of `scipy.signal.upfirdn` has been corrected, resulting outputs may now be shorter for some combinations of up/down ratios and input signal and filter lengths.

### scipy.special changes

### scipy.spatial changes


Other changes
-------------
* Shims designed to ensure the compatibility of scipy with Python 2.7 have now been removed.
* Many warnings due to unused imports and unused assignments have been addressed.