As described in the [README](https://github.com/PyFstat/PyFstat/blob/master/README.md),
one of the options for installing PyFstat is [conda](https://docs.conda.io/en/latest/).

At the moment, we are not releasing PyFstat directly to conda-forge,
but you can install `pip` in any conda environment and use it to install PyFstat.

If you don't have your own preferred environment already,
you can start from an
[igwn environment](https://computing.docs.ligo.org/conda/)
(contains many gravitational-wave data analysis tools, warning: huge download size!)
or from a minimal clean environment using a recipe like the following:
```yaml
name: pyfstat
channels:
    - conda-forge
    - defaults
dependencies:
    - lalsuite
    - pip
    - pip:
      - pyfstat
```
1. save the above code block as a `pyfstat.yml` file
1. run
```
conda env create -f pyfstat.yml
conda activate pyfstat
```

Note that, unlike a pure `pip` install, this **will** automatically include a full set of ephemerides!

Be warned though that behaviour on later updating the lalsuite and/or pyfstat installations has **not been tested**. Probably, only ever updating `lalsuite` through `conda`, and only `pyfstat` and other custom dependencies through `pip`, will be safest.