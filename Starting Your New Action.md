To start, prepare a new module by creating a folder named `json` containing a file named `json.lua`, and placing it [somewhere Premake can find it](Locating-Scripts). If you need a little background on Premake modules, see [Developing-Modules].

Here is the skeleton of our new action, which should placed into `json.lua`:

```lua
--
-- Export all solution and project information as JSON files.
-- For more information, see the full action building tutorial at:
--
--   https://github.com/premake/premake-core/wiki/Adding-a-New-Action
--

	local m = {}

--
-- Register a new "json" command line action and wire it up to the functions
-- that actually do the work of generating the JSON files.
--

	newaction {
		-- required metadata, used on command line and in --help text
		trigger = "json",
		description = "Export project information as JSON",

		-- called before any solutions or projects are generated
		onStart = function()
			print("Starting JSON generation")
		end,

		-- generate one solution specified in the script
		onSolution = function(sln)
			printf("Generating JSON for solution '%s'", sln.name)
		end,

		-- generate one project specified in the script
		onProject = function(prj)
			printf("Generating JSON for project '%s'", prj.name)
		end,

		-- called after solutions and projects are generated
		execute = function()
			print("Executing JSON action")
		end,

		-- called after all solutions and projects are generated
		onEnd = function()
			print("JSON generation complete")
		end
	}

	return m
```

To see our new action in action, we'll need to require it into an existing project or system script.

```lua
require "json"

solution "MySolution"
	configurations { "Debug", "Release" }

project "MyProject"
	-- etc.
```

At which point, we can trigger the action from teh command line and see its functions get called.

```
$ premake5 json
Building configurations...
Running action 'json'...
Starting JSON generation
Generating JSON for solution 'MySolution'
Generating JSON for project 'MyProject'
Executing JSON action
JSON generation complete
Done.
```

Quick side note: if you'd like to make this or any third-party module available without having to add a `require()` to every project script, just add it to your [system script](System-Scripts).

```lua
require "json"
```

