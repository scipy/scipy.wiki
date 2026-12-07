*This file contains release note entries for the SciPy 2.0.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://github.com/scipy/scipy/blob/main/doc/source/release/1.12.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 2.0.0 Release Notes

*Note: Scipy 2.0.0 has not been released yet*

SciPy 2.0.0 is the culmination of X months of hard work. It contains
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

### scipy.datasets improvements

### scipy.differentiate improvements

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

### scipy.interpolate improvements

- The new ``clamp_values`` argument of `scipy.interpolate.make_lsq_spline` allows creating least-squares spline fits with predefined values at the endpoints of the interpolation interval: ``spl = make_lsq_spline(x, y, t, clamp_values=(42, None))`` will satisfy ``spl(x[0]) == 42``.

### scipy.io improvements

### scipy.linalg improvements

- The BLAS and LAPACK functions of `scipy.linalg.blas` and `scipy.linalg.lapack` are provided through C++ wrappers instead of the f2py tool. These were the last consumers of f2py and hence the f2py dependency is removed.
- `scipy.linalg.cython_blas` and `scipy.linalg.cython_lapack` were upgrade to Reference LAPACK version 3.9.1
- The LAPACK function families `?gesvdx`, `?pbcon`, `?lansb` are now available in `scipy.linalg.lapack` namespace.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements

A new global optimizer, `scipy.optimize.biteopt` (BITmask Evolution OPTimization) was added. `biteopt` provides a competitive alternative for difficult global optimisation problems and showed strong benchmark performance.


### scipy.signal improvements

* The behavior of `scipy.signal.ShortTimeFFT`'s methods `stft`, `stft_detrend` and `spectrogram` was fixed for calculating very short slices. Previously, incorrect STFTs were produced when the length of the padding on side was longer than the utilized signal slice (PR #26418).

### scipy.sparse improvements

### scipy.spatial improvements

### scipy.special improvements

### scipy.stats improvements

Array API Standard Support
--------------------------

Deprecated features and future changes
--------------------------------------

Expired deprecations
--------------------
* The deprecated parameter `precenter` of `scipy.signal.lombscargle` has been removed (PR #25234).

Backwards incompatible changes
------------------------------

- The private `_cpointer` attribute on `scipy.linalg.blas` and `scipy.linalg.lapack` functions, an f2py implementation detail, is no longer present. Use `scipy.linalg.cython_blas` / `scipy.linalg.cython_lapack` for direct access from compiled code.
- The `.pxd` Cython headers for `scipy.linalg.cython_blas` / `scipy.linalg.cython_lapack` were updated to no longer contain any parameter names. All function arguments were already expected to be passed positionally, given that that's the natural way to call BLAS and LAPACK functions, and because in Fortran names aren't semantically meaningful and are regularly changed.

Other changes
-------------

- ``hypothesis`` is now an optional test dependency: property-based tests are
  skipped when it is not installed. This removes the Rust toolchain requirement
  for running the test suite on platforms without prebuilt ``hypothesis`` wheels.
