The Visual Studio, Makefile, and other exporters included in Premake are all "actions". They take the information from your project scripts and perform an action: in these examples, they output project files for specific toolsets.

Premake provides the ability to create your own actions. These can be simple one time operations like preparing a working copy of your source code for first use, or complex support for an entirely new toolset.

This tutorial walks through the process of creating a new action that outputs project information in [JSON format](https://en.wikipedia.org/wiki/JSON).

* [Starting Your New Action](Starting-Your-New-Action)
* [Generating Project Files](Generating-Project-Files)
* Working with Configurations
* (More to come!)
