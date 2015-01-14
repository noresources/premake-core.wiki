Premake provides an ever-growing list of build settings that you can tweak; the following table lists some of the most common configuration tasks with a link to the corresponding functions. For a comprehensive list of available settings and functions, see the [Project API](Project_API) and [Lua Library Additions](Lua_Library_Additions).

If you think something should be possible and you can't figure out how to do it, see [Getting Help](Getting_Help).

|                                                 |                                                          |
|-------------------------------------------------|----------------------------------------------------------|
| Specify the type of binary output (library, executable) | [kind](kind)                                     |
| Specify source code files                       | [files](files), [removefiles](Removing_Values)           |
| Define compiler or preprocessor symbols         | [defines](defines)                                       |
| Locate include files                            | [includedirs](includedirs)                               |
| Set up precompiled headers                      | [pchheader](pchheader), [pchsource](pchsource)           |
| Link libraries, frameworks, or sibling projects | [links](links), [libdirs](libdirs)                       |
| Enable debugging information                    | [flags](flags)                                           |
| Optimize for size or speed                      | [optimize](optimize)                                     |
| Add arbitrary build flags                       | [buildoptions](buildoptions), [linkoptions](linkoptions) |
| Set the name of location of compiled targets    | [targetname](targetname), [targetdir](targetdir)         |
