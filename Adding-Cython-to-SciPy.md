As mentioned on the [Cython website](https://cython.org/):
> Cython is an optimising static compiler for both the Python programming language and the extended Cython programming language (based on Pyrex). It makes writing C extensions for Python as easy as Python itself.

If your code currently performs a lot of loops in Python, it might benefit from compilation with Cython. This document is intended to be a very brief introduction to adding Cython code to SciPy: just enough to see how to use Cython with SciPy. Once you have your code compiling, you can learn more about how to optimize it by reviewing the [Cython documentation](http://docs.cython.org/en/latest/).

# Example
[`scipy.optimize._linprog_rs.py`](https://github.com/scipy/scipy/blob/master/scipy/optimize/_linprog_rs.py) contains the implementation of the revised simplex method for `scipy.optimize.linprog`. The revised simplex method performs many elementary row operations on matrices, and thus was a natural candidate to speed up with Cython. 

Note that `scipy/optimize/_linprog_rs.py` imports the `BGLU` and `LU` classes from `._bglu_dense` exactly as if they were regular Python classes. But they're not. `BGLU` and `LU` are Cython classes defined in [`/scipy/optimize/_bglu_dense.pyx`](https://github.com/scipy/scipy/blob/master/scipy/optimize/_bglu_dense.pyx). There is nothing about the way they are imported or used that suggests that they are written in Cython; the only way so far that we can tell they are Cython classes is that they are defined in a file with a `.pyx` extension.

Even in `/scipy/optimize/_bglu_dense.pyx`, most of the code resembles Python. The most notable difference are the [`cimport`s](https://cython.readthedocs.io/en/latest/src/userguide/sharing_declarations.html), [`cdef`s](https://notes-on-cython.readthedocs.io/en/latest/function_declarations.html), and [Cython decorators](https://cython.readthedocs.io/en/latest/src/userguide/numpy_tutorial.html). And none of these are strictly necessary. Without them, the pure Python code can still be compiled by Cython. The Cython language extensions are \*just\* tweaks to improve performance.

Besides writing your code in a `.pyx` file, the only thing you need to do for your compiled Cython code to be used by SciPy is to add a line to the `setup.py` file corresponding with the SciPy subpackage in which your code lives. Note in [`scipy/optimize/setup.py`](https://github.com/scipy/scipy/blob/master/scipy/optimize/setup.py) the line
`config.add_extension('_bglu_dense', sources=['_bglu_dense.c'])`
where `_bglu_dense.c` is a file that will be automatically generated from `_bglu_dense.pyx` when SciPy is built.

# Excercise
To be continued...