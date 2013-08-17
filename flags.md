The following flags have been added or modified. See [the full list here](/premake/premake-stable/wiki/flags).

| Flag              | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| ExcludeFromBuild  | Exclude a source code file from the build, for the current configuration. |
| MultiProcessorCompile | Enable Visual Studio to use multiple compiler processes when building. | 
| NoBufferSecurityCheck | Turn off stack protection checks. |
| NoCopyLocal       | Prevent referenced assemblies from being copied to the target directory (C#). |
| NoImplicitLink | Disable Visual Studio's default behavior of automatically linking dependent projects. |
| NoRuntimeChecks   | Disable Visual Studio's [default stack frame and uninitialized variable checks](http://msdn.microsoft.com/en-us/library/8wtf2dfz.aspx) on debug builds. |
