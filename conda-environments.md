As described in the [README](https://github.com/PyFstat/PyFstat/blob/master/README.md),
one of the options for installing PyFstat is [conda](https://docs.conda.io/en/latest/).

If you don't have it on your system yet,
the fastest/easiest method is to install the minimal `Miniconda` distribution,
following the instructions for your operating system at
[here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/).

Since v1.8.0, PyFstat is available [directly from conda-forge](https://anaconda.org/conda-forge/pyfstat).

Any of these ways of installing PyFstat from conda-forge
will automatically include a full set of ephemerides,
and you shouldn't need to download those manually.

In the commands below,
we use the improved installer
[mamba](https://mamba.readthedocs.io/)
instead of plain `conda`,
since it resolves dependencies much faster.
If you can't or don't want to use it,
just replace all `mamba` with `conda`.

# creating a new environment

To not have PyFstat interfere with any of your other setups
and to start from a minimal clean environment:

1. download [pyfstat.yml](https://raw.githubusercontent.com/PyFstat/PyFstat/master/etc/pyfstat.yml)
1. run
```
mamba env create -f pyfstat.yml
mamba activate pyfstat
```
or, from the main directory of a git clone, run:
```
mamba env create -f etc/pyfstat.yml
mamba activate pyfstat
```

## development environment

If you plan to contribute to PyFstat development,
instead definitely start from a clone and then please do
```
NO_LALSUITE_FROM_PYPI=1 mamba env create -f etc/pyfstat-dev.yml
mamba activate pyfstat-dev
```
If you get an error like `does not appear to be a Python project: neither 'setup.py' nor 'pyproject.toml' found`,
you likely ran the `create` command from a different relative path to the `.yml` file;
but the final dev-mode installation of PyFstat itself from its repo only works
if you run this command from the repo's main directory as indicated above.

Note that the `NO_LALSUITE_FROM_PYPI` environment variable is set
to avoid pulling in the `lalsuite` monolithic dependency from PyPI,
while we already have the `lalpulsar` and other specific requirements installed from conda.

And in this case don't forget to run afterwards one more command
to set you up for automated code quality checks:
```
pre-commit install
```

# adding to an existing environment

Alternatively, if you prefer to [manage your own conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html),
you can simply
* add `pyfstat` as a dependency to an existing recipe
* or, to install PyFstat into your currently active environment, just run
```## 
mamba install -c conda-forge pyfstat 
```

# igwn environments

Most of the dependencies of PyFstat (but not PyFstat itself so far)
are also contained in the [igwn environments](https://computing.docs.ligo.org/conda/)
which contain many gravitational-wave data analysis tools.
(Warning: huge download size!)

# updating to a new release

To update after a new release,
it might be smartest to just wipe and recreate your environment.
Alternatively, being aware of possible side effects,
and especially only if you have not manually installed/upgraded any packages with `pip` in the same environment:
```
mamba update -c conda-forge pyfstat
```
(Note the `-c conda-forge` is important, otherwise it will change a lot of packages to the default channel.)

# optional dependency: pycuda

If you want to use the `pycuda` implementation of the transient-CW detection statistics,
you also need to add the corresponding package to your `.yml` file,
or in an existing environment do
```
mamba install -c conda-forge pycuda
```
Depending on your operating system, that may already be sufficient, or you may _also_ have to do
```
mamba install -c conda-forge compilers cudatoolkit-dev
```
(or add those two packages to the `.yml`)
to get a working `nvcc` with a compatible `gcc`.

Or better yet, you could add these dependencies to your copy of the .yml recipe.