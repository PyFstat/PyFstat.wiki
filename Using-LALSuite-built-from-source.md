If you prefer to make your own LALSuite installation
[from source](https://git.ligo.org/lscsoft/lalsuite/),
make sure it is **swig-enabled** and contains at least the `lal` and `lalpulsar` packages.

LALsuite should be compiled *after creating a virtual environment or conda environment*
[as strongly recommended earlier in this document](#installation),
for it must be installed alongside the Python executable,
but *before installing PyFstat*, as failing to do so may result in
incompatible versions of LALSuite subpackages being installed on the same environment.

More specifically, the `--prefix` option in LALSuite's `configure`
should point to the folder containing Python's `bin` and `lib` folder.
For a miniconda installation installed at `/home/opt/miniconda3`,
that folder would be `/home/opt/miniconda3/envs/<name-of-the-environment>`.

Following lalsuite instructions from their README,
at the step where it tells you to run `./configure`,
an example minimal line would be e.g.:
```
./configure --prefix=`<path-to-conda-environment>`\
    --disable-all-lal\
    --enable-lal\
    --enable-lalpulsar\
    --enable-swig-python
```

In case of installing in different locations (i.e. running `./configure` with different prefixes), 
make sure to run `make clean` once before the usual `make` and `make install`.
