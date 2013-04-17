In an effort to begin centralizing things, I've [moved the documentation for this feature over to the Premake-stable wiki](/premake/premake-stable/wiki/Custom%20Build%20Commands).

Note that previous syntax, using buildrule(), has been deprecated. The new syntax (described on the wiki page linked above) is more consistent with the rest of Premake's APIs (and so can use the already existing validation and path processing) and can also be used with Makefile projects, keeping everything a little simpler.

### More complex example ###

* [Qt build rules draft](Qt build rules draft) (user contributed)