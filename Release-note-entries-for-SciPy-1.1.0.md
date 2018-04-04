*This file contains release note entries for the SciPy 1.1 release.  PR authors and maintainers can add descriptions here when a PR gets merged.  The release manager will then integrate those into the release notes in the main repo.  The reason for doing it this way is to avoid merge conflicts that would happen if many PRs each add a bit to those release notes.  See [gh-7794](https://github.com/scipy/scipy/pull/7794#issuecomment-329409333) for discussion on how we arrived at this mechanism.*

*To authors: if you're unsure about the formatting, please follow an example from https://raw.githubusercontent.com/scipy/scipy/master/doc/release/0.19.0-notes.rst*

# SciPy 1.1 release notes



## New features

### ``scipy.optimize`` improvements

The method ``trust-constr`` have been added to the function ``scipy.optimize.minimize``. The method switches between two implementations depending on the problem definition. For equality constrained problems it is an implementation of a trust-region sequential quadratic programming solver and, when inequality constraints  are imposed, it swiches to a trust-region interior point method. Both methods are appropriate for large scale problems. Quasi-Newton options ``BFGS`` and ``SR1`` were implemented and can be use to approximate second order derivatives for this new method. Also, finite-differences can be used to approximate either first-order or second-order derivatives.


## Deprecated features


## Backwards incompatible changes

Functions in the `ndimage` module now always return their output array. Before this most functions only returned the output array if it had been allocated by the function, and would return `None` if it had been provided by the user.


## Other changes