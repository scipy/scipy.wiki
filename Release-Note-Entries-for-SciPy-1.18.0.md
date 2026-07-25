*This file contains release note entries for the SciPy 1.18.0 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://github.com/scipy/scipy/blob/main/doc/source/release/1.12.0-notes.rst*

*Note also that the material on this page should be written in reST syntax. For literal text and routine names etc., use double backticks --- for parts where you want source code link, write the fully qualified name with single backticks, e.g. `` `scipy.sparse.linalg` ``*

----

# SciPy 1.18.0 Release Notes

*Note: Scipy 1.18.0 has not been released yet*

SciPy 1.18.0 is the culmination of X months of hard work. It contains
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

### scipy.misc improvements

### scipy.ndimage improvements

### scipy.optimize improvements

* The `'trust_constr'` method for `minimize` was adjusted so that if the `x` array would result in infeasible constraints, and those constraints were marked as `keep_feasible`, then the objective function is not called with that `x` array.
* The `'COBYQA' method for `minimize` now supports being called concurrently by multiple threads. Previously, multiple threads calling this function would only run one at a time.

### scipy.signal improvements

* `lfilter_zi` was refactored for improved numerical stability and efficiency. It raises now a `ValueError` if parameter `a` has leading zeros, i.e., `a[0] == 0`, since `lfilter` and `filtfilt` do not support that as well. Furthermore, a `ValueError` instead of a `LinAlgError` is raised if the filter is unstable due to having a pole at `z = 1`  (PR #24198).

### scipy.sparse improvements

### scipy.spatial improvements

### scipy.special improvements
- The accuracy of the following functions was improved: `scipy.special.bdtrik`, `scipy.special.bdtrin`, `scipy.special.nbdtrik`, `scipy.special.nbdtrin`

### scipy.stats improvements
- The accuracy of `scipy.stats.pmean` with tiny, nonzero ``p`` has been improved.

Array API Standard Support
--------------------------

Deprecated features and future changes
--------------------------------------

- passing ``lwork`` parameter to ``scipy.linalg.qr`` has been deprecated. The functionality was rarely used; the function computes the optimal size of the work arrays automatically, therefore users should simply remove their uses of the ``lwork`` parameter.

- The sparse construction functions ``kron``, ``kronsum`` and ``build_diag`` choose return type ``sparray`` or ``spmatrix`` depending on the type of the sparse input arrays. When no inputs are sparse, the output is chosen to be ``spmatrix``. That has been deprecated. The return type when no inputs are sparse will be changing to sparray. You can control the output type by ensuring that at least one input array is sparse. If any are sparray, the output will be sparray. If all sparse inputs are spmatrix, the output will be spmatrix.

Expired deprecations
--------------------


Backwards incompatible changes
------------------------------
- The output of `scipy.stats.rankdata` is now always of a floating point dtype - the result dtype of the input and a Python ``float``.

- The behavior of the ``residuals`` returned by ``scipy.linalg.lstsq`` has been changed. For ``lapack_driver == "gelsy"`` or the system being either underdetermined or square, empty residuals are still returned. For ``lapack_driver == "gesld"/"gelss"`` in combination with an overdetermined system a non-empty residual is always returned. However, in the case where a slice is not full column rank, the corresponding residual is set to ``NaN``. 

- The 2nd output object of `scipy.stats.contingency.crosstabs` when kwarg ``sparse=True`` is now a sparse array holding the counts instead of a sparse matrix. This allows it to be nD, so can accept more than 2 sequences as inputs, but it is a different class. Most operations work the same for sparse arrays and matrixes with notable differences for matrix: * means matmul and always-2D. For more info see :ref:Migration from spmatrix to sparray <migration_to_sparray>.

Other changes
-------------

- The vendored Boost.Math was updated from 1.89.0 to 1.91.0 
