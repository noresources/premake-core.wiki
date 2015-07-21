A Premake module is simply a Lua script that follows a few extra conventions:

* the name of the script file is the name of the module
* the script should be placed in a folder of the same name
* the folder should be placed [somewhere Premake can find it](Locating-Scripts)

Otherwise, it is just like a Lua module. Here's a (somewhat silly) example:

```lua
local m = {}

-- a private variable
local secretNumber = 13

-- a private function
local function makeSecret(x)
  return x + secretNumber -- ssh, don't tell anyone
end

-- a public variable
m.luckyNumber = 7

-- a public version
function m.makeLucky(x)
  return x * m.luckyNumber
end

return m
```

To use this module, save it [somewhere on Premake's search paths](Locating-Scripts) as `lucky/lucky.lua`. You can then use it from your project scripts like so:

```lua
-- load the module
local luck = require('lucky')

-- call a public function on the module
local luckyEight = luck.makeLucky(8)
```

`require()` is [Lua's standard module loading function](http://www.lua.org/pil/8.1.html) (though the version in Premake has been extended to support [more search locations](Locating-Scripts)). The first time a module is required, Lua will load it and return the module's namespace table (the `m` in our example above). If the module is later required again, the same namespce table will be returned, without reloading the scripts.

Note that if you decide you want to [share your module] with other people, there are a [few other considerations to make](Sharing-Your-Module).
