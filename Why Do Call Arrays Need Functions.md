*"Hang on a minute,"* you're now thinking. *"Why do I need to override a function, call it to get the table, and then insert my new call? Why don't you just have a global table? Then I could insert my new call and skip that override business."*

In other words, why could the list of functions look like this instead?

```lua
m.elements.project = {
	m.xmlDeclaration,
	m.project,
	m.projectConfigurations,
	m.globals,
	m.importDefaultProps,
	m.configurationPropertiesGroup,
	m.importExtensionSettings,
	m.propertySheetGroup,
	m.userMacros,
	m.outputPropertiesGroup,
	m.itemDefinitionGroups,
	m.assemblyReferences,
	m.files,
	m.projectReferences,
	m.importExtensionTargets,
}

-- then I could do this:

table.insertafter(m.elements.project, m.xmlDeclaration, myNewFunction)

-- instead of this!

premake.override(m.elements, "project", function(base, prj)
	local calls = base(prj)
	table.insertafter(calls, m.xmlDeclaration, myNewFunction)
end)
```

The answer: that would break the ability to override those functions. Let me explain...

The functions being included in the array are resolved at the time the code is evaluated. For a global table (or a local outside of any function) that means at the time the script is first executed.

When the code is executed, `m.project` (perhaps better thought of here as `m["project"]`) is evaluated and *the function it represents* is stored into the array. Kind of like this:

```lua
m.elements.project = {
	function: 0x10017b280
	function: 0x100124dd0
	function: 0x10017b2c0
	-- and so on...

}
```

That's all well and good: `m.project` evaluates to `function: 0x100124dd0` and that's what is in the array.

Now what happens if we override it?

```lua
premake.override(m, "project", function(base, prj)
	print("All your base are belong to us")
	base(prj)
end)
```

`premake.override()` takes your new replacement function and assigns it to `m.project` (or `m["project"]` if that's easier to visualize). Which means that symbol now evaluates to a different address, say `function: 0x100300360`.

If you call `m.project(prj)` directly, your replacement function will be called as expected. However, since `m.elements.project` has already been evaluated, it still points to the original function `function: 0x100124dd0`. Which means when the Visual Studio project is generated, your override will be ignored.

So getting to the point: by putting the table inside a function, we defer evaluation *until the function is actually called*. Since all of the user scripts are called before the Visual Studio project is generated, your override will already be in place, `m.project` will evaluate to your replacement function (`function: 0x100300360` instead of `function: 0x100124dd0`), and the correct function will be called.


### Okay but I have a better idea... ###

We're always looking to improve! [Let us know over on the developer forums!](https://groups.google.com/forum/#!forum/premake-development).
