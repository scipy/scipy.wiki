*This file contains release note entries for the SciPy 1.8.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.8.0 Release Notes

*Note: Scipy 1.8.0 has not been released yet*

SciPy 1.8.0 is the culmination of X months of hard work. It contains
many new features, numerous bug-fixes, improved test coverage and better
documentation. There have been a number of deprecations and API changes
in this release, which are documented below. All users are encouraged to
upgrade to this release, as there are a large number of bug-fixes and
optimizations. Before upgrading, we recommend that users check that
their own code does not use deprecated SciPy functionality (to do so,
run your code with ``python -Wd`` and check for ``DeprecationWarning`` s).
Our development attention will now shift to bug-fix releases on the
1.7.x branch, and on adding new features on the master branch.

This release requires Python >=3.X and NumPy >=1.X.X (NumPy >= 1.X.X
for Python >= 3.X).

For running on PyPy, PyPy3 >= X.X and NumPy >=1.X.X are required.

Highlights of this release
--------------------------

New features
------------

### scipy.cluster improvements

### scipy.constants improvements

### scipy.fft improvements

### scipy.fftpack improvements

### scipy.integrate improvements

`scipy.integrate.quad_vec` introduces a new optional keyword-only argument,
`args`. `args` takes in a tuple of extra arguments if any (default is `args=()`), which
is then internally used to pass into the callable function (needing these extra arguments)
which we wish to integrate. Fixes [#14412](https://github.com/scipy/scipy/issues/14412)

### scipy.interpolate improvements

`scipy.interpolate.BSpline` has a new method, `design_matrix`, which constructs a design matrix
of b-splines in the sparse CSR format.

### scipy.io improvements

### scipy.linalg improvements

`scipy.linalg` gained three new public array structure investigation functions. 
`scipy.linalg.bandwidth` returns information about the bandedness of an array
and can be used to test for triangular structure discovery, while 
`scipy.linalg.issymmetric` and `scipy.linalg.ishermitian` tests the array for exact and 
approximate symmetric/Hermitian structure.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements

`scipy.optimize.check_grad` introduces two new optional keyword only arguments,
`direction` and `seed`. `direction` can take values, `'all'` (default), in which
case all the one hot direction vectors will be used for verifying the
input analytical gradient function and `'random'`, in which case a random
direction vector will be used for the same purpose. `seed` (default is `None`) 
can be used for  reproducing the return value of `check_grad` function. It will be 
used only when `direction='random'`.
The `scipy.optimize.minimize` `TNC` method has been rewritten to use Cython bindings. This also
fixes an issue with the callback altering the state of the optimization.

### scipy.signal improvements

### scipy.sparse improvements

An array API has been added to facilitate the ecosystem-wide transition away from the matrix API.
We recommend that new work uses these array objects: `bsr_array`, `coo_array`, etc.  Please refer
to the `scipy.sparse` docstring for more information.

`maximum_flow` introduces optional keyword only argument, `method` which accepts either,
`'edmonds-karp'`(Edmonds Karp algorithm) or `'dinic'`(Dinic's algorithm).
Moreover, `'dinic'` is used as default value for `method` which means that Dinic's 
algorithm is used for computing maximum flow unless specified. See, the comparison
between the supported algorithms in [this comment](https://github.com/scipy/scipy/pull/14358#issue-684212523).

Parameters ``atol, btol`` now default to 1e-6 in `scipy.sparse.linalg.isolve.lsmr` to match with
default values in `scipy.sparse.linalg.isolve.lsqr`.

Add the Transpose-Free Quasi-Minimal Residual algorithm (TFQMR) for general nonsingular non-Hermitian linear systems in `scipy.sparse.linalg.isolve.tfqmr`.

The sparse SVD library PROPACK is now vendored with SciPy, and an interface is exposed via `scipy.sparse.svds` with `solver='PROPACK'`. For some problems, this may be faster and/or more accurate than the default, ARPACK. 

### scipy.spatial improvements
`scipy.spatial.transform.Rotation` now supports item assignment and has a new `concatenate` method.
`scipy.spatial.distance.minkowski` now also supports ``0<p<1``.
Add `scipy.spatial.distance.kulczynski1` in favour of `scipy.spatial.distance.kulsinski` which will be deprecated in the next release.

### scipy.special improvements

The new function `scipy.special.log_expit` computes the logarithm of the logistic sigmoid
function.  The function is formulated to provide accurate results for large positive and
negative inputs, so it avoids the problems that would occur in the naive implementation
``log(expit(x))``.

A suite of five new functions for elliptic integrals: `scipy.special.ellipr{c,d,f,g,j}`.
These are the [Carlson symmetric elliptic integrals](https://dlmf.nist.gov/19.16), which
have computational advantages over the classical Legendre integrals. Previous versions
included some elliptic integrals from the Cephes library
(`scipy.special.ellip{k,km1,kinc,e,einc}`)
but was missing the integral of third kind (Legendre's Pi), which can be evaluated using
the new Carlson functions. The new Carlson elliptic integral functions can be evaluated in
the complex plane, whereas the Cephes library's functions are only defined for real inputs.

Several defects in `scipy.special.hyp2f1` have been corrected. Approximately correct values
are now returned for `z` near `exp(+-i*pi/3)`, fixing [#8054](https://github.com/scipy/scipy/issues/8054).
Evaluation for such `z` is now calculated through a series derived by [López and Temme (2013)](https://arxiv.org/abs/1306.2046) that converges in these regions. In addition, degenerate cases with one or more of `a`, `b`, and/or
`c` a non-positive integer are now handled in a manner consistent with 
[mpmath's hyp2f1 implementation](https://mpmath.org/doc/current/functions/hypergeometric.html), which fixes
[#7340](https://github.com/scipy/scipy/issues/7340). These fixes were made as part of an effort to rewrite the
Fortran 77 implementation of hyp2f1 in Cython piece by piece. This rewriting is now roughly 50% complete.


### scipy.stats improvements

`scipy.stats.qmc.LatinHypercube` introduces two new optional keyword-only arguments,
`optimization` and `strength`. `optimization` is either None or ``random-cd``. In the latter,
random permutations are performed to improve the centered discrepancy.
`strength` is either 1 or 2. 1 corresponds to the classical LHS while 2 has better sub-projection
properties. This construction is referred to as an orthogonal array based LHS of strength 2.
In both cases, the output is still a LHS.

`scipy.stats.qmc.Halton` is faster as the underlying Van der Corput sequence was
ported to Cython.

The `alternative` parameter was added to the `kendalltau` and `somersd` function to allow one-sided hypothesis testing.

Add `scipy.stats.gzscore` to calculate the geometrical z score.

Random variate generators to sample from arbitrary univariate non-uniform continuous
and discrete distributions have been added to the new `scipy.stats.sampling` submodule.
Implementations of a C library UNU.RAN (http://statmath.wu.ac.at/software/unuran/) are
used for speed and performance. The generators added are:

- `TransformedDensityRejection`
- `DiscreteAliasUrn`
- `NumericalInversePolynomial`
- `DiscreteGuideTable`
- `SimpleRatioUniforms`


Deprecated features
-------------------

Namespaces that were private but happened to miss underscores have been deprecated. These include:

- ``scipy.signal.spline``
- ``scipy.ndimage.filters``
- ``scipy.ndimage.fourier``
- ``scipy.ndimage.measurements``
- ``scipy.ndimage.morphology``
- ``scipy.ndimage.interpolation``

All functions in these namespaces are accessible from their respective public namespace
(e.g. ``scipy.signal``). See https://github.com/scipy/scipy/issues/14360 for more details.

`NumericalInverseHermite` has been deprecated from `scipy.stats` and moved to the
`scipy.stats.sampling` submodule. It now uses the C implementation of the UNU.RAN library so
the result of methods like `ppf` may wary slightly. Parameter `tol` has been deprecated
and renamed to `u_resolution`. The parameter `max_intervals` has also been deprecated and
will be removed in a future release of SciPy.


Backwards incompatible changes
------------------------------

- SciPy has raised the minimum compiler versions to GCC 6.3 on linux and VS2019 on windows.
In particular, this means that SciPy may now use C99 and C++14 features. For more details
see [here](https://docs.scipy.org/doc/scipy/reference/dev/toolchain.html).
- The result for empty bins for `scipy.stats.binned_statistic` with the builtin ``'std'``
metric is now ``nan``, for consistency with ``np.std``.
- The function ``scipy.spatial.distance.wminkowski`` has been removed. To achieve the same results as before,
please use the ``minkowski`` distance function with the (optional) ``w=`` keyword-argument for the given weight.

Other changes
-------------
Some Fortran 77 code was modernized to be compatible with NAG's nagfor Fortran compiler (see, e.g., https://github.com/scipy/scipy/pull/13229).