# Revamp scipy.fftpack

* NumPy now has [pocketfft](https://github.com/numpy/numpy/pull/11888), we should also have it for SciPy.
* It would be good to have a backend system for fft implementations, such as pyfftw, mkl-fft, and possibly cupy.
* The APIs of numpy.fft and scipy.fftpack [should agree better](https://github.com/scipy/scipy/issues/2487). This is a lower priority because it's hard (requiring lots of discussion on impact on users if we deprecate things, etc.), but it's an important one as well.

(text adapted from [scipy-dev](https://mail.python.org/pipermail/scipy-dev/2018-December/023221.html))