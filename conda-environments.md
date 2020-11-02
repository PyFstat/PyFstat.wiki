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
all you need to do for adding PyFstat to it is
```
conda install -c conda-forge pyfstat 
```
Alternatively, you can start from an
[igwn environment](https://computing.docs.ligo.org/conda/)
(contains many gravitational-wave data analysis tools, warning: huge download size!)
or from a minimal clean environment using a recipe like the following:
```yaml
name: pyfstat
channels:
    - conda-forge
    - defaults
dependencies:
    - pyfstat
```
1. save the above code block as a `pyfstat.yml` file
1. run
```
conda env create -f pyfstat.yml
conda activate pyfstat
```

Note that, unlike a pure `pip` install, this **will** automatically include a full set of ephemerides,
and you don't need to download those manually.

Be warned though that behaviour on later updating the lalsuite and/or pyfstat installations has **not been tested**. Probably, only ever updating `lalsuite` through `conda`, and only `pyfstat` and other custom dependencies through `pip`, will be safest.