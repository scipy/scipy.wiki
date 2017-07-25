Motivation
----------

SciPy relies extensively on LAPACK and BLAS libraries and for that reason the SciPy building process involves linking to these Fortran sources. 
While building NumPy/SciPy is still a quite problematic area in Windows systems for the average users, the situation for Linux and OSX systems is quite the opposite if the documentation is followed. In the building procedure  for OSX systems, many users rely on the readily-provided Accelerate Framework by Apple, which among other tools, includes LAPACK and BLAS libraries.

Recently, this convenience that many still enjoy for OSX systems, has become a bottleneck for the SciPy development team for various reasons, mainly for the following: 

- Apple support for Accelerate (as for other Apple code) is opaque.  Bug reports, and replies to reports, are [private to the Apple engineers](https://developer.apple.com/bug-reporting/).  As a result we find ourselves having to patch around bugs that are due to Accelerate (e.g. [gh-7131](https://github.com/scipy/scipy/pull/7131), [#7050](https://github.com/scipy/scipy/issues/7050)). Because of the opaque support process, the Accelerate framework bugs are difficult to discover/blame.
- The APIs implemented by the LAPACK and BLAS libraries are outdated by about a decade.  Currently the LAPACK version is 3.7.1 vs. Accelerate's 3.2.1 from 2009.  This is an issue because Scipy cannot make use of recently introduced functionality in LAPACK (e.g. [gh-6831](https://github.com/scipy/scipy/pull/6831), [#7500](https://github.com/scipy/scipy/issues/7500)). Internal LAPACK deprecations create extra maintenance efforts across different versions (e.g., [#5266](https://github.com/scipy/scipy/issues/5266)).
- The new features to-be-added to SciPy are blocked by the absence of routines introduced in later versions LAPACK/BLAS libraries.
- Known issues/deprecations of LAPACK/BLAS need to be addressed at the SciPy level since later fixes can't be incorporated which adds complication for build processes.

We have thus far defaulted to maintaining Accelerate support because:

- Accelerate is present on every Mac, meaning that we do not have to install other libraries in order to build Numpy.
- It appears to be optimized for the hardware it is running on.
- At least by reputation, Accelerate has top-of-range or competitive performance.
- [Some users](http://vtk.1045678.n5.nabble.com/VTK-and-Python-on-OS-X-El-Capitan-tp5734265p5734280.html) want Accelerate support specifically, usually because they believe it gives the best performance.

We might be getting to the point where the cons outweigh the pros.  We are therefore considering alternative build options for OSX. This document is a summary of various discussions, mainly under [gh-6051](https://github.com/scipy/scipy/pull/6051).  

For any alternative building process, Accelerate (or parts of) needs to be overshadowed (See [gh-2620](https://github.com/scipy/scipy/pull/7131) for a similar attempt which was cancelled). 

## Options

See also discussion at [OpenBLAS for OSX numpy thread](https://mail.python.org/pipermail/numpy-discussion/2016-June/075681.html) continued [here](https://mail.python.org/pipermail/numpy-discussion/2016-July/075700.html).

### Keep supporting Accelerate as we do now

**Pros**: least effort, building/installing SciPy on OS X is easy.

**Cons**: cannot make use of recently introduced functionality in LAPACK (e.g. [gh-6831](https://github.com/scipy/scipy/pull/6831)) or fix bugs that are due to Accelerate (e.g. [gh-7131](https://github.com/scipy/scipy/pull/7131), [#7050](https://github.com/scipy/scipy/issues/7500)). Internal LAPACK deprecations create extra maintenance efforts across different versions (e.g., [#5266](https://github.com/scipy/scipy/issues/5266))

### Drop Accelerate support completely

**Pros**: can move to LAPACK x.y.z, can remove Accelerate patching in ``scipy._build_utils``

**Cons**: some people want to use Accelerate for performance reasons (see above). We force users to install another BLAS/LAPACK which is not easy right now. This could be addressed by shipping OpenBLAS with the Scipy wheel, or by packaging OpenBLAS as a wheel.  Packaging OpenBLAS as a wheel is a significant amount of work, ~~because the specification for native library wheels has not been agreed or implemented - see [this PR of the spec](https://github.com/pypa/wheel-builders/pull/2).~~ we (@njsmith) know how to do it and have implemented the nasty binary rewriting stuff that's required, but work is still needed to set up build scripts etc. But in any case we don't need to decide this now, because we already have the infrastructure to ship OpenBLAS inside the wheel, just like we do on Linux.

Shipping a Numpy / OpenBLAS wheel is relatively trivial, using the existing [multibuild](https://github.com/matthew-brett/multibuild) / [delocate](https://github.com/matthew-brett/delocate) machinery - see [this PR](https://github.com/MacPython/numpy-wheels/pull/1) for the changes required.  The Delocate program copies the OpenBLAS library into the Numpy wheel.

### Keep using Accelerate BLAS but shadow LAPACK

The actual discussion is difficult to summarize and needs to be read through in [gh-6051](https://github.com/scipy/scipy/pull/6051). A brief recollection of the ideas proposed
- Using ``vecLibFort``, see https://github.com/scipy/scipy/pull/6051#issuecomment-225431271
- Just bundling missing + broken routines: https://github.com/scipy/scipy/pull/6051#issuecomment-225431600

and other possible options. 

**Pros**: Still utilize Accelarete for build convenience selectively.

**Cons**: Issues such as Integer overflow ([gh-7131](https://github.com/scipy/scipy/pull/7131)) is even present in fundamental BLAS functions like `*GEMM`. Even if we build LAPACK on top of Accelerate's CBLAS, it will still possibly be unstable and do not shield SciPy from further bugs in Accelerate.

## Other considerations

### Which minimum LAPACK version to support

See https://github.com/scipy/scipy/pull/6051#issuecomment-265656371

### ABI issues with shadowing

MKL also uses a g77 ABI, see https://github.com/scipy/scipy/pull/6051#issuecomment-225431914 

### NumPy-related Impact

The scenario in which SciPy drops support for Accelerate but NumPy stays with it, has not been discussed yet.

There is also some discomfort raised in the NumPy mailing list about linking to Accelerate. A blocking issue example has been provided about multiprocessing which can be read [in this mailing list thread (with a quote from Apple)](https://mail.scipy.org/pipermail/numpy-discussion/2012-August/063589.html). This problem was due to a bug in multiprocessing and is fixed in Python 3.4 and later; Accelerate was POSIX compliant but multiprocessing was not.

## Rejected alternatives

Dropping all of LAPACK into SciPy (see https://github.com/scipy/scipy/pull/6051#issuecomment-266380190).