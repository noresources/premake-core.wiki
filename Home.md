Welcome to the **Premake 5  User Guide**!

## noresources changes
Each change to premake has its own branch
### linkmode
For macOS and Linux

Define a new `linkmode` API to select how sibling shared libraries should be linked and how to set
* `linkmode "Default"`: Use RPATH (the new default behavior)
* `linkmode "System"`: Use -l/-L (same as RelativeLinks flags)
* `linkmode "Absolute"`: links using shared library full path

For more information, see the [Google group discussion](https://groups.google.com/forum/#!topic/premake-development/h_jWScfbBb0)

## Getting Started ##

* [What Is Premake?](What-Is-Premake)
* [Getting Premake](Getting-Premake)
* [Using Premake](Using-Premake)
* [Building Premake](Building-Premake)
* [Getting Help](Getting-Help)
* [Who Uses Premake?](Who-Uses-Premake)
* [About This Wiki](About_This_Wiki)

## Writing Premake Scripts ##

* [Your First Script](Your-First-Script)
* [Workspaces and Projects](Workspaces-and-Projects)
* [Scopes and Inheritance](Scopes-and-Inheritance)
* [Adding Source Files](Adding-Source-Files)
* [Linking](Linking)
* [Configurations and Platforms](Configurations-and-Platforms)
* [Filters](Filters)
* [Build Settings](Build_Settings)
* [Command Line Arguments](Command_Line_Arguments)
* [Using Modules](Using-Modules)
* [More Topics…](Topics)

## Extending Premake ##

* [Introduction](Extending-Premake)
* [Code Overview](Code-Overview)
* [Coding Conventions](Coding-Conventions)
* [Overrides and Call Arrays](Overrides-and-Call-Arrays)
* [Developing Modules](Developing-Modules)
* [Adding a New Action](Adding-a-New-Action)
* Adding a New Toolset

## Premake Reference ##

* [Project API](Project-API)
* [Lua Library Additions](Lua-Library-Additions)
* [Available Modules](Modules)
* [Supported Feature Matrix](Feature-Matrix)
* [What's New in 5.0](What's-New-in-5.0)
* [Migrating From 4.x](Migrating-From-4.x)

## Contributing to Premake ##

* [How You Can Help](How-To-Help)
* [Development Roadmap](Development-Roadmap)
* [How To Submit Changes](Contribution-Guidelines)