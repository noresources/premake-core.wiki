Now let's extend our new action to actually output some workspace and project files so we can begin to get a sense for how things work.

First we need to know what we want to generate. Let's start with a very simple Premake project script.

```lua
workspace "Greetings"
	configurations { "Debug", "Release" }

project "HelloApp"
	kind "ConsoleApp"
	language "C++"
	files { "hello.h", "hello.cpp" }
```

There are, of course, many ways we could express this in JSON. For the purposes of this tutorial, we'll start by creating two files, one named `Greetings.workspace.json`...

```js
"workspace": {
	"name": "Greetings",
	"projects": [
		"HelloApp": {
			"path": "HelloApp.project.json"
		}
	]
}
```

...and another named `HelloApp.project.json`.

```js
"project": {
	"name": "MyConsoleApp",
	"uuid": "B19F86AA-524E-4260-B200-243C70F2DA04",
	"kind": "ConsoleApp",
	"language": "C++"
}
```

(We'll come back to the configurations and the source code files later.)

