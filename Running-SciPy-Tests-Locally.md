Basic test writing and execution from within the Python interpreter is documented in the [NumPy/SciPy Testing Guidelines](https://github.com/numpy/numpy/blob/master/doc/TESTS.rst.txt). This page includes information about running tests from the command line using SciPy's `runtests.py`, which permits greater control. _Note: Before beginning, ensure that [`pytest`](https://docs.pytest.org/en/latest/) is installed._

To run all tests, navigate to the root SciPy directory at the command line and execute
```
python runtests.py -v
```
where `-v` activates the `--verbose` option. This builds SciPy (_TODO: Where?_) and runs the tests.

To run tests on a particular submodule, such as `optimize`, use the `--submodule` option:
``` 
python runtests.py -v -s optimize
```

To run a particular test module, such as [`scipy/optimize/tests/test_linprog.py`](https://github.com/scipy/scipy/blob/master/scipy/optimize/tests/test_linprog.py), use the `--test` option:
``` 
python runtests.py -v -t scipy/optimize/tests/test_linprog.py
```

To run a test class, such as `TestLinprogIPDense` from `test_linprog.py`:
``` 
python runtests.py -v -t scipy/optimize/tests/test_linprog.py::TestLinprogIPDense
```

To run a particular test, such as `test_unknown_solver` from `test_linprog.py`:
``` 
python runtests.py -v -t scipy/optimize/tests/test_linprog.py::test_unknown_solver
```

For tests within a class, you need to specify the class name and the test name:
``` 
python runtests.py -v -t scipy/optimize/tests/test_linprog.py::TestLinprogIPDense::test_nontrivial_problem
```

Other useful options include:
- `-c` or `--coverage` to output test line coverage information in `scipy/build/coverage` _Note: [`pytest-cov`](https://pypi.org/project/pytest-cov/) must be installed`_
- `-n` or `--no-build` to prevent SciPy from updating the build before testing
- `-j` or `--parallel` to engage multiple cores when building SciPy
- `-g` or `--debug` to run a debug build _Note: what is a debug build?_
- `-m` or `--mode` `full` to run the full test suite, including slow tests. For example, `python runtests.py -g -m full`
- `--` to send remaining command line arguments to `pytest` instead of `runtest.py`. For instance, while `-n` sent to `pytest.py` activates the `--no-build` option, `-n` sent to `pytest` runs the tests on multiple cores; e.g. `python runtests.py -- -n 4` runs tests using four cores. _Note: [`pytest-xdist`](https://pypi.org/project/pytest-xdist/) must be installed for testing on multiple cores._

Other options not documented here are listed in the `main` function of the source code for [`runtests.py`](https://github.com/scipy/scipy/blob/master/runtests.py). For much more information about `pytest`, see the [`pytest` documentation](https://docs.pytest.org/en/latest/usage.html).

## Tips:
If you built SciPy from source but are having trouble running tests after a change to the codebase, try deleting the `scipy/build` directory. This forces `runtest.py` to completely rebuild SciPy before performing tests.
