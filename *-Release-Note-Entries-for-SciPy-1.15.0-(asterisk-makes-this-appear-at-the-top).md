*This file contains release note entries for the SciPy 1.15.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://github.com/scipy/scipy/blob/main/doc/source/release/1.12.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.15.0 Release Notes

*Note: Scipy 1.15.0 has not been released yet*

SciPy 1.15.0 is the culmination of X months of hard work. It contains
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
Sparse arrays are now fully functional for 1-D and 2-D arrays. We recommend that all new code use sparse arrays and that developers start to migrate their existing code from sparse matrix to sparse array: `scipy.sparse.migration_to_sparray`. Both `sparse.linalg` and `sparse.csgraph` work with either sparse matrix or sparse array and work internally with sparse array.

A transition has started towards unifying the SciPy API with regards to random number generation, as outlined in [SPEC-7](https://scientific-python.org/specs/spec-0007/). The uniform API provided by this SPEC will:

- standardize the usage of the ``rng`` keyword, eventually deprecating the usage of other parameter names.
- deprecate the setting of a global seed via `np.random.seed`
- transition from `np.random.RandomState` to `np.random.Generator`

For further details please visit the SPEC-007 specification.


New features
------------

### scipy.cluster improvements

### scipy.constants improvements

### scipy.datasets introduction

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements
* The `QUADPACK` Fortran77 package has been ported to C.

### scipy.interpolate improvements

- `scipy.interpolate.AAA` adds the AAA algorithm for barycentric rational approximation of real or complex functions.

- `scipy.interpolate.FloaterHormannInterpolator` adds barycentric rational interpolation.

- New functions `scipy.interpolate.make_splrep` and `scipy.interpolate.make_splprep` implement construction of smoothing splines. The algorithmic content is equivalent to FITPACK (`splrep` and `splprep` functions, and `*UnivariateSpline` classes) and the user API is consistent with `make_interp_spline`: these functions receive data arrays and return a `scipy.interpolate.BSpline` instance.

- New generator function `scipy.interpolate.generate_knots` implements the FITPACK strategy for selecting knots of a smoothing spline given the smoothness parameter, `s`. The function exposes the internal logic of knot selection that `splrep` and `*UnivariateSpline` was using.

### scipy.io improvements

### scipy.linalg improvements
* `scipy.linalg.interpolative` Fortran77 code has been ported to Cython.

### scipy.misc improvements

### scipy.ndimage improvements
* Several additional filtering functions now support an axes argument that specifies which axes of the input filtering is to be performed on. These include `correlate`, `convolve`, `generic_laplace`, `laplace`, `gaussian_laplace`, `derivative2`, `generic_gradient_magnitude`, `gaussian_gradient_magnitude` and `generic_filter`.

### scipy.optimize improvements
* The vendored HiGHS library has been upgraded from 1.4.0 to 1.8.0, bringing accuracy and performance improvements to solvers. 
* The `MINPACK` Fortran77 package has been ported to C.
* The `L-BFGS-B` Fortran77 package has been ported to C.

### scipy.signal improvements

### scipy.sparse improvements
* A migration guide is now available for moving from sparse.matrix to sparse.array in your code/library. 
* Sparse arrays now support indexing for 1-D and 2-D arrays. So, sparse arrays are now fully functional for 1-D and 2D.
* n-D sparse arrays in COO format can now be constructed, reshaped and used for basic arithmetic.
* New functions `sparse.linalg.is_sptriangular` and `sparse.linalg.spbandwidth` mimic the existing dense tools `linalg.is_triangular` and `linalg.bandwidth`.
* `sparse.linalg` and `sparse.csgraph` now work with sparse arrays. Be careful that your index arrays are 32-bit. We are working on 64bit support.

### scipy.spatial improvements

### scipy.special improvements

- The factorial functions ``special.{factorial,factorial2,factorialk}`` now offer an extension to the complex domain by passing the kwarg ``extend='complex'``. This is opt-in because it changes the values for negative inputs (which by default return 0), as well as for some integers (in the case of ``factorial2`` and ``factorialk``; for more details, check the respective docstrings).

### scipy.stats improvements

Deprecated features
-------------------
- Functions `scipy.linalg.interpolative.rand` and `scipy.linalg.interpolative.seed` have been deprecated and will be removed in SciPy 1.17.0.
- Complex inputs to `scipy.spatial.cosine` and `scipy.spatial.correlation` have been deprecated and will raise an error in SciPy 1.17.0.
- `scipy.stats.find_repeats` is deprecated as of SciPy 1.15.0 and will be removed in SciPy 1.17.0. Please use `numpy.unique`/`numpy.unique_counts` instead.
- `scipy.linalg.kron` is deprecated in favour of `numpy.kron`.
- Using object arrays and longdouble arrays in `scipy.signal` convolution/correlation functions (`scipy.signal.correlate`, `scipy.signal.convolve` and `scipy.signal.choose_conv_method`) and filtering functions (`scipy.signal.lfilter`, `scipy.signal.sosfilt`) has been deprecated as of SciPy 1.15.0 and will be removed in SciPy 1.17.0.

Expired deprecations
--------------------
- The wavelet functions in `scipy.signal` have been removed. This includes `daub`, `qmf`, `cascade`, `morlet`, `morlet2`, `ricker`, and `cwt`. User should use `pywavelets` instead.
- ``scipy.signal.cmplx_sort`` has been removed.
- ``scipy.integrate.quadrature`` and ``scipy.integrate.romberg`` have been removed in favour of `scipy.integrate.quad`.
- ``scipy.stats.rvs_ratio_uniforms`` has been removed in favour of `scipy.stats.sampling.RatioUniforms`.
- `scipy.special.factorial` now raises an error for non-integer scalars when ``exact=True``.
- `scipy.integrate.cumlative_trapezoid` now raises an error for values of ``initial`` other than ``0`` and ``None``.
- Complex dtypes now raise an error in `scipy.interpolate.Akima1D` and `scipy.interpolate.Pchip`
- ``special.btdtr`` and ``special.btdtri`` have been removed.
- The default of the ``exact=`` kwarg in ``special.factorialk`` has changed from True to False.

Backwards incompatible changes
------------------------------

``interpolate.BSpline.integrate`` output is now always a numpy array. Previously, for 1D splines the output was a python float or a 0D array depending on the value of the ``extrapolate`` argument.

Other changes
-------------
- SciPy endorsed [SPEC 7](https://scientific-python.org/specs/spec-0007/), which proposes a ``rng`` argument to control pseudorandom number generation (PRNG) in a standard way. In many cases, this will change the behavior of the function unless the argument is already an instance of `np.random.Generator`.
  - Effective in SciPy 1.15.0:
    - This argument has been added to the following functions: `scipy.cluster.kmeans`, `scipy.cluster.kmeans2`, `scipy.interpolate.BarycentricInterpolator`, `scipy.interpolate.barycentric_interpolate`, `scipy.linalg.clarkson_woodruff_transform`, `scipy.optimize.basinhopping`, `scipy.optimize.differential_evolution`, `scipy.optimize.dual_annealing`, `scipy.optimize.check_grad`, `scipy.optimize.quadratic_assignment`, `scipy.sparse.random`,  `scipy.sparse.random_array`,  `scipy.sparse.rand`,  `scipy.sparse.linalg.svds`, `scipy.spatial.transform.Rotation.random`, `scipy.spatial.distance.directed_hausdorff`, `scipy.stats.BootstrapMethod`, `scipy.stats.PermutationMethod`, `scipy.stats.bootstrap`, `scipy.stats.permutation_test`, `scipy.stats.dunnnett`, all `scipy.stats.qmc` classes that consume random numbers, and `scipy.stats.sobol_indices`.
    - When passed by keyword, the ``rng`` argument will follow the SPEC 7 standard behavior: the argument will be normalized with ``np.random.default_rng`` before being consumed.
    - When passed by position or legacy keyword, the behavior of the argument will remain unchanged (for now).
  - Beginning in SciPy 1.17.0: 
    - Keyword use of the legacy argument will begin to emit a ``DeprecationWarning`` about the keyword argument's removal.
    - Positional use of the legacy argument will emit a ``FutureWarning`` about the upcoming change in interpretation of the argument. For instance, integers will be normalized by ``np.random.default_rng`` rather than ``np.random.RandomState``, so the random number stream will change.
    - Reliance on the default argument value (``None``) will emit a ``FutureWarning`` if ``np.random.seed`` was used to control the random state, as the state will be nondeterministic in the future.
  - In SciPy 1.19.0, the legacy argument will be removed and the ``rng`` argument will follow the new behavior whether passed by keyword or position (if permitted).
  In all cases, users can avoid future disruption by proactively passing an instance of ``np.random.Generator`` by keyword ``rng``. For more details, see [SPEC 7](https://scientific-python.org/specs/spec-0007/).