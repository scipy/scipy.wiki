_Note: there are currently no plans for a SciPy 2.0 release, this is just a wish list for things that seem not justified to do in a 1.x release. Please feel free to add items._

- Removing all the compatibility shims for private APIs (see https://github.com/scipy/scipy/issues/14360)
- Possibly making changes to the return types for non-numpy-array input (i.e., not coercing with `np.asarray` by default)
- Removing `scipy.misc`
- Removing other used-but-questionable functionality, such as `signal.cwt` and other wavelet and spline functionality in `signal`
- Decide on the fate of control-related parts of `signal`, in particular `ltisys`, either retire them or commit to an overhaul with possible breakage.