PyFstat requires paths to earth and sun ephemerides files
in order to use the `lalpulsar.ComputeFstat` module and various `lalapps` tools.
Historically, this was a bit of a tricky business.
But recent releases of the `lal` and `lalpulsar` dependencies from `conda`,
or `lalsuite` from PyPI,
include a sufficient minimal set of such files
(the `[earth/sun]00-40-DE405` default versions)
and no further setup should be needed.
The same should be true if you have built and installed LALSuite from source,
and set your paths up properly through something like
`source $MYLALPATH/etc/lalsuite-user-env.sh`.

Anyway, we preserve this fallback information here if you run into any trouble of the "file not found" type,
or want to use different versions,
you can manually download files from
[this directory](https://git.ligo.org/lscsoft/lalsuite/-/tree/master/lalpulsar/lib).
You then need to tell PyFstat where to find these files,
by creating a `~/.pyfstat.conf` file in your home directory which looks like
```
earth_ephem = '/home/<USER>/lalsuite-install/share/lalpulsar/earth00-19-DE405.dat.gz'
sun_ephem = '/home/<USER>/lalsuite-install/share/lalpulsar/sun00-19-DE405.dat.gz'
```
Paths set in this way will take precedence over lal's default resolution logic.

You can also manually specify ephemerides files when initialising
each PyFstat class with the `earth_ephem` and `sun_ephem` arguments.

NOTE: The alternative of relying on environment variables
(as previously recommended by PyFstat's documentation)
is considered deprecated by LALSuite maintainers
and is no longer supported by current PyFstat versions.