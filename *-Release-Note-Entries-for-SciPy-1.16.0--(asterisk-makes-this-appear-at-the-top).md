*This file contains release note entries for the SciPy 1.16.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://github.com/scipy/scipy/blob/main/doc/source/release/1.12.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.X.0 Release Notes

*Note: Scipy 1.X.0 has not been released yet*

SciPy 1.X.0 is the culmination of X months of hard work. It contains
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

### scipy.io improvements

### scipy.linalg improvements
- All functions in the `scipy.linalg` namespace that accept array arguments now support N-dimensional arrays to be processed as a batch. See :ref:`linalg_batch` for details.

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements
* Several of the `minimize` methods, and the `least_squares` function, have been given a `workers` keyword. This allows parallelization of some calculations via a map-like callable, such as [`multiprocessing.Pool`](https://docs.python.org/3/library/multiprocessing.html#multiprocessing.pool.Pool). These parallelization opportunities typically occur during numerical differentiation. This can greatly speed-up minimization when the objective function is expensive to calculate.

### scipy.signal improvements
* A new function `firwin_2d` for the creation of a 2-D FIR Filter using the 1-D window method was added (#18375). 

### scipy.sparse improvements

### scipy.spatial improvements

* A new class `RigidTransform` is available in `transform` submodule.
  It provides functionality to convert between different representations of rigid transforms in 3D space, its application to vectors and transform composition.
  It follows the same design approach as `scipy.spatial.transform.Rotation`.

### scipy.special improvements


### scipy.stats improvements


Array API Standard Support
--------------------------
*Experimental* support for array libraries other than NumPy has been added to existing sub-packages in recent versions of SciPy. Please consider testing these features by setting an environment variable ``SCIPY_ARRAY_API=1`` and providing PyTorch, JAX, or CuPy arrays as array arguments. Features with support added for SciPy 1.16.0 include:

Deprecated features and future changes
--------------------------------------

Expired deprecations
--------------------

Backwards incompatible changes
------------------------------
- Several of the `scipy.linalg` functions for solving a linear system (e.g. `scipy.linalg.solve`) documented that the RHS argument must be either 1-D or 2-D but did not always raise an error when the RHS argument had more the two dimensions. Now, many-dimensional right hand sides are treated according to the rules specified in :ref:`linalg_batch`.

Other changes
-------------
