# Notes for developers

## contributing guide

* see https://github.com/PyFstat/PyFstat?tab=readme-ov-file#contributing-to-pyfstat

## installing a dev environment with all tools enabled

* see https://github.com/PyFstat/PyFstat#optional-dependencies
* and https://github.com/PyFstat/PyFstat/wiki/conda-environments#development-environment

## codespell

* to fix errors interactively, run on the relevant file(s) like this:
```
codespell -w -i 3 pyfstat/core.py
```

## building docs locally

```
pip install pyfstat[docs]
sphinx-build -M html docs/source/ docs/
```

## updating docs after adding a new module

1. `cd docs`
2. `sphinx-apidoc -f -o source ../ ../versioneer.py ../setup.py`
3. important: use `git add -p` to only add the added submodule bit in `pyfstat.rst` and _not_ kill/overwrite the custom text at the start of the two files, discard those other parts of the diff please.

## maintainers
 see https://github.com/PyFstat/PyFstat/wiki/maintainer-notes