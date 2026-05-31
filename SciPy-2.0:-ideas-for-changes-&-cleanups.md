_This is a wish list for things that seem not justified to do in a 1.x release. See https://discuss.scientific-python.org/t/making-array-types-support-public-scipy-2-0/2355 for discussion towards planning a 2.0 release._

Larger items:

- Removing all the compatibility shims for private APIs (see [#14360](https://github.com/scipy/scipy/issues/14360) and others, e.g. [#14919](https://github.com/scipy/scipy/pull/14919))
- Possibly making changes to the return types for non-numpy-array input (i.e., not coercing with `np.asarray` by default)
- Removing `scipy.misc`
- Removing `scipy.stats.mstats` (gh-22194)
- Removing other used-but-questionable functionality, such as `signal.cwt` and other wavelet and spline functionality in `signal`
- Decide on the fate of control-related parts of `signal`, in particular `ltisys`, either retire them or commit to an overhaul with possible breakage.
- Consider removing `spmatrix` now that we have `sparray`?
- ~API redesign of the statistical distribution.~ Remove old distribution infrastructure.
- Orthography choice for parameters named lambda.
- Remove `scipy.fftpack`??
- Enforce consistent policy for position-only and keyword-only parameters.
- Return objects with attributes rather than tuples to facilitate future additions.
- Remove uarray
- SPEC07 RNG behaviour changes 
- ~Orthography choice for seeding. `rng, seed, random_state`, etc.~ (done, SPEC 7)
- Deduplicate kdtree apis
- Remove legacy APIs

Individual APIs that are clumsy, bad practice, or would need backwards incompatible changes for some reason and we'd prefer not to have in a minor release:
- The `output` dtype for `ndimage` functions is a union of `ndarray`, a `np.dtype` instance, or a string specifier for a dtype (e.g., `'f'`). Such unions are poor practice, and a problem for using type annotations, dispatching, etc. Consider standardizing to a single type of input for the `output` keyword here.