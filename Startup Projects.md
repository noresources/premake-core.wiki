Not an addition really, just a clarification of how to manage the "startup project" for Visual Studio. I suppose this should end up in a FAQ or the like?

Visual Studio stores the current startup project in the solution's *.suo file. This is a per-user binary file that contains the complete editor state, including breakpoints, window locations, and much more. It appears to use an OLE container format, the format of which changes from version to version, and even between service packs. As a result, there really isn't any canonical way to Premake to set this value for a solution.

The best available workaround is to list your startup project first in your Premake script. This will place it first in the generated solution and, absent any .suo file to override it, will cause Visual Studio to select it as the startup project.

...unless you use solution groups. In which case, Visual Studio will sort all of your groups and project alphabetically, and whatever project ends up first after that sorting will become the startup project.