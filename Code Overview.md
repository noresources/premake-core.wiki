Premake's source code tree is structured like so:

* Execution starts the C code host, at `src/host/premake_main.c` and `src/host/premake.c`. The `src/host` folder contains all of Premake's native C language code. We try to keep this to a minimum, using C only when it is necessary to interact with the underlying system, or when a Lua implementation turns out to be too slow.
* Execution moves into Lua in `src/_premake_main.lua`, which contains Premake's main control flow, and `src/_premake_init.lua`, which sets up the environment including the project API, command line arguments, and so on.
* `src/actions` contains the exporters for the built-in actions, which currently includes Visual Studio, GNU Make. We are in the process of moving these into the `modules` folder, which currently contains CodeLite, MonoDevelop, and Xcode exporters.
* `src/base` contains Premake's "internal" (because this is Lua, nothing is really internal, and you can extend or override pretty much anything) logic
* `src/tools` contains the adapters for the command line build tools, such as GCC and Clang.
* `modules` contains third-party modules that have been promoted to official status and are now distributed as part of Premake. As we move forward, more of Premake's built-in features will be moved to modules (we'll [cover modules](Introducing-Modules) a little later in this guide).

The high-level program flow is:

* Execution starts at `main()` in `src/host/premake_main.c`
* Calls `premake_init()` in `src/host/premake.c` to start the Lua runtime and install Premake's native code customications to the scripting environment.
* Calls `premake_execute()` in `src/host/premake.c` to locate and run `_premake_main.lua`, then call `_premake_main()`.
	* On load, `_premake_main.lua` executes all of the other required Premake Lua scripts, including `_premake_init.lua`, which performs much of the environment setup.

**More to come...**
