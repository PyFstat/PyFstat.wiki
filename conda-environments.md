As described in the [README](https://github.com/PyFstat/PyFstat/blob/master/README.md),
one of the options for installing PyFstat is [conda](https://docs.conda.io/en/latest/).

If you don't have it on your system yet, you can install either the
stripped down [`Miniconda`](https://conda.pydata.org/miniconda.html) package,
or the full-featured [`Anaconda`](https://www.anaconda.com/products/individual#Downloads).
(These are essentially the same,
but the `Anaconda` version installs a variety of useful packages such as `numpy` and `scipy` by default).
The fastest/easiest method is to follow your OS instructions
[here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/)
which will install `Miniconda`.

Since v1.8.0, PyFstat is available [directly from conda-forge](https://anaconda.org/conda-forge/pyfstat).

If you prefer to [manage your own conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html),
you can simply
* add `pyfstat` as a dependency to an existing recipe
* or, to install PyFstat into your currently active environment, just run
```
conda install -c conda-forge pyfstat 
```

Alternatively, to not have PyFstat interfere with any of your other setups
and to start from a minimal clean environment:
1. download [pyfstat.yml](files/pyfstat.yml "pyfstat.yml")
1. run
```
conda env create -f pyfstat.yml
conda activate pyfstat
```

Most of the dependencies of PyFstat (but not PyFstat itself so far)
are also contained in the [igwn environments](https://computing.docs.ligo.org/conda/)
which contain many gravitational-wave data analysis tools.
(Warning: huge download size!)

Note that, unlike a pure `pip` install, any of these ways of installing PyFstat from conda-forge
**will** automatically include a full set of ephemerides,
and you don't need to download those manually.

To update after a new release, please do
```
conda update -c conda-forge pyfstat
```
(Note the `-c conda-forge` is important, otherwise it will change a lot of packages to the default channel.)