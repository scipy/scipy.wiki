Motivation
----------

SciPy relies extensively on LAPACK and BLAS libraries and for that reason the SciPy building process involves linking to these Fortran sources. 
While building NumPy/SciPy is still a quite problematic area in Windows systems for the average users, the situation for Linux and OSX systems is quite the opposite if the documentation is followed. In the building procedure  for OSX systems, many users rely on the readily-provided Accelerate Framework by Apple, which among other tools, includes LAPACK and BLAS libraries.

Recently, this convenience that many still enjoy for OSX systems, has become a bottleneck for the SciPy development team for various reasons, mainly for the following: 

- There is absolutely no support for Accelerate from the Apple side. There is also no reply or accepted/rejected flag for bug reports.
- The LAPACK and BLAS libraries are outdated by about a decade (current the LAPACK version is 3.7.1 vs. Accelerate's 3.2.1 from 2009)
- Due to the lack of maintenance, the Accelerate framework bugs are difficult to discover/blame.
- The new features to-be-added to SciPy are blocked by the absence of routines introduced in later versions LAPACK/BLAS libraries.
- Known issues/deprecations of LAPACK/BLAS need to be addressed at the SciPy level since later fixes can't be incorporated which adds complication for build processes.

Therefore, alternative build options for OSX is being sought after. This document is a summary of various discussions, mainly under [gh-6051](https://github.com/scipy/scipy/pull/6051).  

For any alternative building process, Accelerate (or parts of) needs to be overshadowed (See [gh-2620](https://github.com/scipy/scipy/pull/7131) for a similar attempt which was cancelled). 

## Options

### Keep supporting Accelerate as we do now

**Pros**: least effort, building/installing SciPy on OS X is easy.

**Cons**: cannot make use of recently introduced functionality in LAPACK (e.g. [gh-6831](https://github.com/scipy/scipy/pull/6831)) or fix bugs that are due to Accelerate (e.g. [gh-7131](https://github.com/scipy/scipy/pull/7131), [#7050](https://github.com/scipy/scipy/issues/7500)). Internal LAPACK deprecations create extra maintenance efforts across different versions (e.g., [#5266](https://github.com/scipy/scipy/issues/5266))

### Drop Accelerate support completely

**Pros**: can move to LAPACK x.y.z, can remove Accelerate patching in ``scipy._build_utils``

**Cons**: some people want to use Accelerate for performance reasons (*citation needed*). We force users to install another BLAS/LAPACK which is not easy right now. This could be addressed by packaging OpenBLAS as a wheel, but that's a significant amount of work too. 

In particular, these are the questions to address

>   - Build and link the library (the easy part)
>   - How do we distribute a binary library using a binary wheel?
>   - In which location do we install the library?
>   - How do we modify the build process to use this library, given that all incantations for linking with Accelerate is upstream in NumPy?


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