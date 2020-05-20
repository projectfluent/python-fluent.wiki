`python-fluent` hosts the code of the following packages available on PyPI:

- [fluent.pygments](https://pypi.python.org/pypi/fluent.pygments)
- [fluent.syntax](https://pypi.python.org/pypi/fluent.syntax)
- [fluent.runtime](https://pypi.python.org/pypi/fluent.runtime)

### Setup

To publish new versions, first follow the [setup instructions for twine](https://packaging.python.org/tutorials/packaging-projects/#uploading-the-distribution-archives) and for the [.pypirc file](https://docs.python.org/3/distutils/packageindex.html#pypirc).

### Publishing new versions

For either package:

 1. From the root, ensure correct file permissions:

        $ git ls-tree --full-tree --name-only -r HEAD | xargs chmod ugo+r
        $ find . -type d | xargs chmod ugo+x

 1. If you normally use a different umask, set umask to 000:

        $ umask 000

 1. `cd fluent.syntax` or `cd fluent.runtime`
 1. Update `setup.cfg` and `CHANGELOG.rst`.
 1. Commit and push. One of:

        $ git commit -m "fluent.pygments X.Y.Z"
        $ git commit -m "fluent.syntax X.Y.Z"
        $ git commit -m "fluent.runtime X.Y.Z"

    Then

        $ git push

 1. [Draft a new release](https://github.com/projectfluent/python-fluent/releases/new) on GitHub.

    - Use `fluent.syntax@X.Y.Z` or `fluent.runtime@X.Y.Z` for the tag name 
    - Use `fluent.syntax X.Y.Z` or `fluent.runtime X.Y.Z` for the release title.
    - Copy the relevant part of the CHANGELOG.

 1. Publish:

        $ rm -rf *.egg-info build dist
        $ python setup.py sdist bdist_wheel
        $ twine upload dist/XXX.tar.gz dist/XXX.whl    # the new packages you just created

----

### The `fluent` package

Up to version 0.10, the `fluent.syntax` module used to be published as [fluent](https://pypi.python.org/pypi/fluent) on PyPI. That package is still available but shouldn't be updated any more.