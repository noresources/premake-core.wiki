*(This page is a work in progress; the [official documentation is here][1]).*

The simplest Premake command is:

    premake5 [action]

Premake defines the following list of actions out of the box; projects may also add their own custom actions.

| Action     | Description                                                         |
|------------|---------------------------------------------------------------------|
| vs2012     | Generate Visual Studio 2012 project files                           |
| vs2010     | Generate Visual Studio 2010 project files                           |
| vs2008     | Generate Visual Studio 2008 project files                           |
| vs2005     | Generate Visual Studio 2005 project files                           |
| gmake      | Generate GNU Makefiles (including [Cygwin][2] and [MinGW][3])       |

You can see a complete list of the actions and other options supported by a project with the command:

    premake5 --help

[1]: http://industriousone.com/premake-quick-start
[2]: http://www.cygwin.com/
[3]: http://www.mingw.org/