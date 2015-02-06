When Premake needs to load a script file, via a call to **dofile()** or **include()**, or a module via a call to **require()**, it will check the following locations, in the specified order, to find it:

* Relative to the currently executing script

* On the path specified by the `--scripts` command line argument

* On the paths listed in the `PREMAKE_PATH` environment variable

* In the `~/.premake` directory

* In the `~/Library/Application Support/Premake` directory (Mac OS X only)

* In the `/usr/local/share/premake` directory

* In the `/usr/share/premake` directory

* In the directory containing the currently running Premake executable.

Note that these search paths also work for modules (e.g. `~/.premake/monodevelop`) and [system scripts](System_Scripts).
