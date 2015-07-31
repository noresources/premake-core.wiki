Now let's extend our new action to actually output some workspace and project files so we can begin to get a sense for how things work.

First we need to know what we want to generate. Let's start with a very simple Premake project script, then we'll figure out how we want it to appear when we translate it to JSON.

```lua
workspace "Greetings"
	configurations { "Debug", "Release" }

project "HelloApp"
	kind "ConsoleApp"
	language "C++"
	files { "hello.h", "hello.cpp" }
```

There are, of course, many ways we could express this in JSON. For the purposes of this tutorial, we'll start by creating two files, starting `Greetings-workspace.json`:

```js
"workspace": {
	"name": "Greetings",
	"projects": [
		"HelloApp": {
			"path": "HelloApp-project.json"
		}
	]
}
```

Workspaces generally are used to manage a list of projects, so we'll try to do the same with our JSON version.

We'll also generate a second file named `HelloApp-project.json`, containing some of the easily accessible project information.

```js
"project": {
	"name": "MyConsoleApp",
	"uuid": "B19F86AA-524E-4260-B200-243C70F2DA04",
	"kind": "ConsoleApp",
	"language": "C++"
}
```

(We'll come back to the configurations and the source code files later.)

### Creating the Files ###

Creating the files is easy: Premake has a built-in function to do just that, which we can leverage in our action's `onWorkspace()` and `onProject()` callbacks.

```lua
-- json/json.lua

premake.modules.json = {}
local m = premake.modules.json

local p = premake

newaction {
	trigger = "json",
	description = "Export project information as JSON",

	-- create a new file with a "-workspace.json" extension and
	-- then call our generateWorkspace() function.
	onWorkspace = function(wks)
		p.generate(wks, "-workspace.json", m.generateWorkspace)
	end,

	-- create a new file with a "-project.json" extension and
	-- then call our generateProject() function.
	onProject = function(prj)
		p.generate(prj, "-project.json", m.generateProject)
	end,
}


function m.generateWorkspace(wks)
	printf("Generating JSON for workspace '%s'", wks.name)
end


function m.generateProject(prj)
	printf("Generating JSON for project '%s'", prj.name)
end


return m
```

The `premake.generate()` function uses the information contained in the workspace or project to create a file with the right name and in the right location on the disk. Once the file has been successfully created and opened, it calls the function we provide as an argument and passes it the corresponding workspace or project object to be exported.

