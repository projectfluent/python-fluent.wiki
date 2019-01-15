`python-fluent` hosts the code of the following packages available on PyPI:

- [fluent.syntax](https://pypi.python.org/pypi/fluent.syntax)

### Setup

To publish new versions, first follow the [setup instructions](http://peterdowns.com/posts/first-time-with-pypi.html) regarding `.pypirc`.

### Publishing new versions

 1. `cd fluent.syntax`
 1. Update `setup.py` and `CHANGELOG.md`.
 1. Commit and push:

        $ git commit -m "fluent X.Y.Z"
        $ git push

 1. [Draft a new release](https://github.com/projectfluent/python-fluent/releases/new) on GitHub.

    - Use `fluent.syntax@X.Y.Z` for the tag name
    - Use `fluent.syntax X.Y.Z` for the release title.
    - Copy the relevant part of the CHANGELOG.

 1. Publish:

        $ python setup.py sdist upload -r pypi
----

### The `fluent` package

Up to version 0.10, the `fluent.syntax` module used to be published as [fluent](https://pypi.python.org/pypi/fluent) on PyPI. That package is still available but shouldn't be updated any more.