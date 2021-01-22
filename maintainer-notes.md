These are internal notes for PyFstat maintainers, especially about preparing **releases**.

# release channels
Currently, a full release should update the following:
* local release tag: https://github.com/PyFstat/PyFstat/releases
* local Docker builds: https://github.com/orgs/PyFstat/packages?repo_name=PyFstat
* Zenodo: https://doi.org/10.5281/zenodo.3967045
* PyPi: https://pypi.org/project/PyFstat/
* Conda forge: https://anaconda.org/conda-forge/pyfstat
* ReadTheDocs documentation: https://pyfstat.readthedocs.io/en/stable/

# release process
1. Decide on a new version name. The scheme is `vx.y.z` where `x=1` until further notice (i.e. until any very significant core rewrite), `y` gets incremented for any significant new features or backwards-incompatible API changes, and `z` gets incremented for any other small changes (bug fixes, minor additions, changes only to documentation or examples, etc).
1. Update the [changelog](https://github.com/PyFstat/PyFstat/blob/master/CHANGELOG.md) on master.
1. The standard release procedure, for simplicity, currently _works directly off master_. If however a bugfix release `vx.y.z+1` to the latest stable release `vx.y.z` is needed while master development has already progressed to a backwards-incompatible point that would require a vx.y+1.z release, but is not ready for that one yet, then a _bugfix release should be made off a separate release branch_. Fork this _after_ updating the changelog for `vx.y.z+1` on master, then merge in or cherry-pick the required bugfix commits.
1. Go to https://github.com/PyFstat/PyFstat/releases , copy the text from the last release notes as a template, and click on "Draft a new release".
1. Update the "tag version" and "Release title" fields to the same `vx.y.z` number and paste the detailed description, updating in it the version number, date and changelog excerpt. Click on "Publish release".