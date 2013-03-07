Managed C++ projects can now link against managed assemblies by explicitly specifying the ".dll" file extension. Unmanaged libraries should continued to be specified without any decoration.


```
#!lua

links {
   "System.dll", 
   "../Libs/nunit.framework.dll",
   "gdi32"
}
```