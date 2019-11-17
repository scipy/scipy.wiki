*This file contains release note entries for the SciPy 1.4 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in Markdown syntax. For literal text and routine names etc., use single backticks `like this` --- for parts where you want source code link, write the fully qualified name e.g. `scipy.sparse.linalg`*

----

# SciPy 1.4.0 Release Notes

*Note: Scipy 1.4.0 has not been released yet*

SciPy 1.4.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.4.x branch, and on adding new features on the master branch.

This release requires Python >=3.5 and NumPy >=1.13.3 (NumPy >= 1.14.5
for Python >= 3.7).

For running on PyPy, PyPy3 6.0+ and NumPy >=1.15.0 are required.


New features
------------

### scipy.cluster improvements

### scipy.constants improvements

`scipy.constants` has been updated with the CODATA 2018 constants.

### scipy.fft added

`scipy.fft` is a new submodule that supersedes the `scipy.fftpack` submodule. For the most part, this is a drop-in replacement for `numpy.fft` and `scipy.fftpack` alike. With some important differences, `scipy.fft`:
- uses NumPy's conventions for real transforms (`rfft`). This means the return value is a complex array, half the size of the full `fft` output. This is different from the output of `fftpack` which returned a real array representing complex components packed together.
- the inverse real to real transforms (`idct` and `idst`) are normalized for `norm=None` in the same way as `ifft`. This means the identity `idct(dct(x)) == x` is now true for all `norm` modes.
- does not include the convolutions or pseudo-differential operators from `fftpack`.

This submodule is based on the pypocketfft library, developed by the author of pocketfft which was recently adopted by NumPy as well. pypocketfft offers a number of advantages over fortran FFTPACK:
- support for `long double` (`np.longfloat`) precision transforms
- faster multi-dimensional transforms using vectorisation
- Bluestein’s algorithm removes the worst-case O(n^2) complexity of FFTPACK
- the global interpreter lock (GIL) is released during transforms
- optional multithreading of multi-dimensional transforms via the `workers` argument

Note that `scipy.fftpack` has not been deprecated and will continue to be maintained but is now considered legacy. New code is recommended to use `scipy.fft` instead, where possible.

### scipy.fftpack improvements
`scipy.fftpack` now uses pypocketfft to perform its FFTs, offering the same speed and accuracy benefits listed for `scipy.fft` above but without the improved API.

### scipy.integrate improvements
New `scipy.integrate.quad_vec` function, providing functionality of `quad` for array-valued functions.

New `OdeSolver` is implemented --- `scipy.integrate.DOP853`. This is a high-order explicit Runge-Kutta method originally implemented in Fortran. Now we provide a pure Python implementation usable through `solve_ivp` with all its features.

### scipy.interpolate improvements


### scipy.io improvements


### scipy.linalg improvements
- New boolean keyword argument `check_finite` for `scipy.linalg.norm`; whether to check that the input matrix contains only finite numbers. Disabling may give a performance gain, but may result in problems (crashes, non-termination) if the inputs do contain infinities or NaNs.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
It is now possible to use linear and non-linear constraints with `scipy.optimize.differential_evolution`, this uses an approach by Lampinen (A constraint handling approach for the differential evolution algorithm. Proceedings of the 2002 Congress on Evolutionary Computation. CEC'02 (Cat. No. 02TH8600). Vol. 2. IEEE, 2002).

`scipy.optimize.linear_sum_assignment` has been re-written in C++ to improve performance, and now allows input costs to be infinite.

### scipy.signal improvements

The implementation of `choose_conv_method` has been updated to reflect the
new FFT implementation. In addition, the performance has been significantly
improved (with rather drastic improvements in edge cases).

### scipy.sparse improvements

It is now possible to use the LOBPCG method in `scipy.sparse.linalg.svds`.

`scipy.sparse.linalg.LinearOperator` now supports the operation ``rmatmat`` for
adjoint matrix-matrix multiplication, in addition to ``rmatvec``.

Multiple stability updates enable float32 support in the LOBPCG eigenvalue solver for symmetric 
and Hermitian eigenvalues problems in `scipy.sparse.linalg.lobpcg`.

A solver for the maximum flow problem has been added as `scipy.sparse.csgraph.maximum_flow`.

`scipy.sparse.csgraph.maximum_bipartite_matching` now allows non-square inputs,
no longer requires a perfect matching to exist, and has improved performance.

### scipy.spatial improvements

The bundled Qhull library was upgraded to version 2019.1,
fixing several issues. Scipy-specific patches are no longer
applied to it.

`scipy.spatial.SphericalVoronoi` now has linear memory complexity, improved performance, and supports single-hemisphere generators. Support has also been added for handling generators that lie on a great circle arc (geodesic input) and for generators in n-dimensions.

`scipy.spatial.transform.Rotation` now includes functions for calculation of a mean rotation, generation of the 3D rotation groups, and reduction of rotations with rotational symmetries.

### scipy.special improvements

- The Voigt profile has been added as `scipy.special.voigt_profile`.
- A real dispatch has been added for the Wright Omega function (`scipy.special.wrightomega`).
- The analytic continuation of the Riemann zeta function has been added. (The Riemann zeta function is the one-argument variant of `scipy.special.zeta`.)
- The complete elliptic integral of the first kind (`scipy.special.ellipk`) is now available in `scipy.special.cython_special`.
- The accuracy of `scipy.special.hyp1f1` for real arguments has been improved.
- The documentation of many functions has been improved.

### scipy.stats improvements
- The generalized inverse Gaussian distribution (`scipy.stats.geninvgauss`) has been added.
- It is now possible to efficiently reuse `scipy.stats.binned_statistic_dd` with new values by providing the result of a previous call to the function.


Deprecated features
-------------------

`scipy` deprecations
--------------------
Support for NumPy functions exposed via the root SciPy namespace is deprecated
and will be removed in 2.0.0. For example, if you use ``scipy.rand`` or
``scipy.diag``, you should change your code to directly use
:func:`numpy.random.rand` or :func:`numpy.diag`, respectively.
They remain available in the currently continuing Scipy 1.x release series.

The exception to this rule is using ``scipy.fft`` as a function --
:mod:`scipy.fft` is now meant to be used only as a module, so the ability to
call ``scipy.fft(...)`` will be removed in SciPy 1.5.0.

In `scipy.spatial.Rotation` methods `from_dcm`, `as_dcm` were renamed to `from_matrix`, `as_matrix`
respectively. The old names will be removed in SciPy 1.6.0.

Backwards incompatible changes
------------------------------

scipy.special changes
---------------------

- The deprecated functions `hyp2f0`, `hyp1f2`, and `hyp3f0` have been removed.
- The deprecated function `bessel_diff_formula` has been removed.
- The function `i0` is no longer registered with `numpy.dual`, so that `numpy.dual.i0` will unconditionally refer to the NumPy version regardless of whether `scipy.special` is imported.
- The function `expn` has been changed to return `nan` outside of its domain of definition (`x, n < 0`) instead of `inf`.

scipy.sparse changes
--------------------

Sparse matrix reshape now raises an error if shape is not two-dimensional,
rather than guessing what was meant. The behavior is now the same as before
SciPy 1.1.0.

Other changes
-------------

The `LSODA` method of `scipy.integrate.solve_ivp` now correctly detects stiff problems.

`scipy.spatial.ckdtree` now accepts and correctly handles empty input data.
`scipy.stats.binned_statistic_dd` now calculates the standard deviation statistic in a numerically stable way. 
`scipy.stats.binned_statistic_dd` now throws an error if the input data contains either `np.nan` or `np.inf`.
Similarly, in `scipy.stats` now all continuous distributions' `.fit()` methods throw an error if the input data contain any instance of either `np.nan` or `np.inf`.