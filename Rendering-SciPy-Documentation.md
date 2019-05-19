SciPy docstrings are rendered to html using [Sphinx](http://www.sphinx-doc.org/en/master/). Writing docstrings is covered in the [numpydoc docstring guide](https://numpydoc.readthedocs.io/en/latest/format.html); this document explains how to check that docstrings render properly.

_For a video walkthrough, please see [Rendering SciPy Documentation with Sphinx](https://youtu.be/kGSYU39EhJQ)._

To render the documentation on your own machine (macOS or Linux):
1. Install [Sphinx](http://www.sphinx-doc.org/en/master/) or ensure that your installation is up to date.
1. In a terminal window, browse to the `scipy/doc` directory. Note the presence of the file `Makefile`.
1. If this is your first time building the docs, execute `git submodule init`. After you've initialized for the first time, enter `git submodule update` instead. Some of the documentation theme files are not distributed with the main `scipy` repository; this keeps them up to date with [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).  
1. Enter `make html-scipyorg`. This uses the [Make build automation tool](https://en.wikipedia.org/wiki/Make_(software)) to execute the documentation build instructions from the `Makefile`. Unfortunately, this can take a while, even for small changes.
1. View the documentation in `scipy/doc/build/html-scipyorg`. You can start with `index.html` and browse or jump straight to the file you're interested in.

Once a PR is opened, you can check that documentation renders correctly on the cloud.
1. At the bottom of the PR, select "Show all Checks".
1. Next to "ci/circleci: build_docs", select "Details".
1. Find the CircleCI job number. This is the 4-5 digit number in the URL of the page you are brought to, and it is listed on the page; e.g. "Jobs >> scipy >> scipy >> pull/10166 >> **13179** (build_docs)". Note that this is _not_ the same as the PR number.
1. Visit `https://circle-artifacts.com/gh/scipy/scipy/13179/artifacts/0/html-scipyorg/index.html` after replacing `13179` with your CircleCI job number.

If you are a SciPy core developer, checking cloud-built documentation becomes a little more convenient. 
1. Log into CircleCI with your GitHub account.
1. Visit the "ci/circleci: build_docs" job page as explained above.
1. Select the "Artifacts" tab and find `index.html`.