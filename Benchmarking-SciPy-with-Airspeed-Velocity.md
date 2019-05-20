As written in the [airspeed velocity (asv) documentation](https://asv.readthedocs.io/en/stable/):
> airspeed velocity (asv) is a tool for benchmarking Python packages over their lifetime. Runtime, memory consumption and even custom-computed values may be tracked. The results are displayed in an interactive web frontend that requires only a basic static webserver to host.

To see what this means, take a look at [airspeed velocity of an unladen scipy](https://pv.github.io/scipy-bench/).  The plots shown are intended to summarize the execution time of a particular test over the commit history of the project; that is, as each commit is merged, the benchmark test is run, its execution time is measured, and the elapsed time is plotted. As SciPy is a web of interconnected code, this is particularly helpful for identifying unintentional regressions: significant increases in the execution time of one or more benchmark tests. It is much easier to fix such a problem when we know 1) that it exists and 2) what commit caused it!

In addition to this automated system, you can run benchmarks locally. This is especially important... 

To be continued