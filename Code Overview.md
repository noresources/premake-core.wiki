## A Quick Tour of Premake ##

The Premake source code is organized into a few different folders:

* `src/actions` contains the code for the built-on actions and exporters, e.g. "vs2012" or "gmake". We are gradually these migrating these into independent modules, but for now they live here.

* `src/base` contains the core Lua scripts, the code that is used to read and process your project scripts, and supporting logic for the actions and exporters.

* `src/host` contains all of the C language code, logic that either can't easily be written in Lua because of the way it needs to interactive with the underlying operating system, or because a Lua implementation would be too slow. We try to keep C code to a minimum and use Lua whenever we can, to enable [overrides and call arrays](Overrides-and-Call-Arrays).

* `src/tools` contains the adapters for command line toolsets like GCC and Clang. We will probably be migrating these toward modules in the near-ish future as well.

* `modules` contains the official set of modules which are distributed as part of Premake. These modules add support for additional languages and toolsets to the core code in the `src` folder.

In addition to those general categories, there are a few special files of note:

* `src/_premake_main.lua` contains the Lua-side program entry point, and is responsible for the main application flow. The C-side program entry point `main()` is located in `src/host/premake_main.c`.

* `src/_premake_init.lua` sets up much of the initial configuration, including all of the project scripting functions, the default set of command line arguments, and the default project configurations.

* `src/_modules.lua` contains the list of built-in modules which are automatically loaded in startup. See [Embedding Modules](Embedding-Modules) for more information.

* `src/_manifest.lua` lists the Lua scripts that should be embedded into the Premake executable when making the release builds. There are separate manifests for Premake's core scripts and each embedded module.


## Code Execution Overview ##

* Execution starts at `main()` in `src/host/premake_main.c`, then moves to `src/host/premake.c`. `premake_init()` installs all of Premake's native C extensions to the Lua scripting environment, and `premake_execute()` finds and runs `src/_premake_main.lua`, which in turn loads all of the scripts listed in `src/_manifest.lua`. It then the `_premake_main()` Lua function to move execution into the scripts.

**More to come...**
