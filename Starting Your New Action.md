When developing something as complex as a new exporter, it is a good idea to build it as a [module](Developing-Modules). Doing so helps organize the code, provides [a way to automate testing](Adding-Unit-Tests), and makes it easy to [share your code with others](Sharing-Your-Module).

So let's start by setting up a module containing a really simple action. Create a new file named `json.lua` and place it into a folder named `json`. Place this `json` folder [somewhere Premake can find it](Locating-Scripts).

Copy this simple skeleton action definition into your `json.lua`:


```lua
-- json/json.lua

premake.modules.json = {}
local m = premake.modules.json

local p = premake

newaction {
	trigger = "json",
	description = "Export project information as JSON",

	onStart = function()
		print("Starting JSON generation")
	end,

	onWorkspace = function(wrk)
		printf("Generating JSON for workspace '%s'", wrk.name)
	end,

	onProject = function(prj)
		printf("Generating JSON for project '%s'", prj.name)
	end,

	execute = function()
		print("Executing JSON action")
	end,

	onEnd = function()
		print("JSON generation complete")
	end
}

return m
```

I'll explain what all of that means in a moment, but first let's try it out and make sure everything is working. To see our new action in action, we'll need to require it into an existing project's `premake5.lua` script.

```lua
require "json"  -- add this to load your module

workspace "MyWorkspace"
	configurations { "Debug", "Release" }

project "MyProject"
	-- etc.
```

Then we can generate that project with our new `json` action and see the `print()` functions get called.

```
$ premake5 json
Building configurations...
Running action 'json'...
Starting JSON generation
Generating JSON for workspace 'MyWorkspace'
Generating JSON for project 'MyProject'
Executing JSON action
JSON generation complete
Done.
```

(Quick side note: if you'd like to make this or any third-party module available without having to add a `require()` to every project script, just put that `require("json")` call in your [system script](System-Scripts) instead.)


### Explain. ###

We start out by creating a table to hold our module's interface. Since we'll be referencing this interface quite a lot in our code, we assign it to a the shortcut `m` for "module".

```lua
premake.modules.json = {}
local m = premake.modules.json
```

We will also be calling functions from the `premake` namespace frequently, so we assign that to the shortcut `p` for "premake".

```lua
local p = premake
```

Now we're ready to register our new action with Premake, using `newaction()`.

```lua
newaction {
	trigger = "json",
	description = "Export project information as JSON",
```

`trigger` is the token that should be typed on the Premake command line to cause our action to be triggered (i.e. `premake5 json`).

`description` is the string which should appear in Premake's help text to describe what our action does. You can view this by running `premake5 --help` against the project script we modified above.

Next, we register callbacks for Premake to use when it is time to export the project:

```lua
onStart = function()
	print("Starting JSON generation")
end,

onWorkspace = function(wrk)
	printf("Generating JSON for workspace '%s'", wrk.name)
end,

onProject = function(prj)
	printf("Generating JSON for project '%s'", prj.name)
end,

execute = function()
	print("Executing JSON action")
end,

onEnd = function()
	print("JSON generation complete")
end
```

`onStart` is called first to indicate that processing has begun.

`onWorkspace` is called once for every workspace that was declared, via the `workspace()` function, in the user's project script.

`onProject` is called once for every project that was declared, via the `project()` function, in the user's project script.

`execute` is called after all projects and workspaces have been processed. This is a good place to put more general code that doesn't require a workspace or project as input, and should only run once.

`onEnd` is called to indicate the processing is complete.

All of these callbacks are optional. If your action doesn't care about workspaces or projects and is oriented more toward pre- or post-processing logic, you can omit `onWorkspace` and `onProject` and just use `execute`. Similarly, if you don't care about the `onStart` and `onEnd` events, you can leave those out.

Finally, we return our module's interface back to the caller (the `require("json")` call in our project or system script).

```lua
return m
```
