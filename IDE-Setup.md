# Introduction

The static and shared library and the applications can be build using [autotools](https://www.gnu.org/software/automake/#documentation). Debugging can be done with [gdb](https://www.gnu.org/software/gdb/documentation/). However, some developers would like to work with an IDE. For Hunspell currently only the use of [Qt Creator](https://en.wikipedia.org/wiki/Qt_Creator) is supported/endorsed. This document describes how to install and configure this IDE to develop for Hunspell.

# Install and configure

 1. [Download the installer for Qt Creator](https://info.qt.io/download-qt-for-application-development) by choosing "Get your open source package" at the bottom left of the page. On the subsequent page, simply choose "Download Now".
 2. After downloading, open Terminal and do:

        cd ~/Downloads
        chmod +x qt-unified-linux-x64-online.run
        ./qt-unified-linux-x64-online.run
 3. In the wizard, you may skip the registration process. When prompted to select components, you may select only QtCreator and disable QT SDK.
     1. Alternatively, install via package manager `sudo apt install qtcreator qttools5-dev`
 4. [Set Up an Autotools Project](https://doc.qt.io/qtcreator/creator-projects-autotools.html).
    Click the menus `Help > About Plugins…`, and select `AutotoolsProjectManager`.
 5. While you are in the Plugins window enable Clang Code Model and Code Beautifier. Restart QtCreator.
 6. Click `File > Open` and open `Makefile.am` in the root of the project.
 7. Set up code style, see below.
 8. Set up debugging, see below.

Optionally:

In order to start Qt Creator, it is useful to create a bash alias. Add to `~/.bash_aliases` the line:

    alias qtcreator='/opt/Qt/Tools/QtCreator/bin/qtcreator'

Activate this alias by running `. ~/.bash_aliases` so that simply typing `qtcreator` will start the IDE. With completion via `qtcr[Tab][Enter]` you will have the quickest way to start it.

After running Qt Creator, personal configuration files are stored in the folder `~/.config/QtProject`. If you mess things up, simply stop Qt Creator, remove that directory and start Qt Creator again and add your personal preferences again.

# Code style formatting

1. Tools > Options > C++ (on the left)
2. Click **Copy** on the Qt style and name it *Linux kernel* and click OK
3. Click **Edit**
4. Set:
    - Tab polity = tabs only
    - Tab size = 8
    - Indent size = 8
    - Align continuation lines = White space
6. Open Tab Alignment
    - Disable "Add extra padding..."
7. OK
8. Tools > Options > Beautifier
9. Tick Enable auto format on save and select Clang Format
10. Go to tab Clang format.
11. Select Use predefined style: File.

Alternatively import the style as described in https://github.com/PanderMusubi/linux-kernel-code-style-formatters.

Before committing, make sure you run `./clang-format.sh` in `src/nuspell` and/or `tests` directories if you made any changes to those directories.

# Debugging 

1.  Enable debug builds:
    1. Click **Projects** on the left bar
    2. Click **Build** on the left
    3. In the **Configure** build step click to expand **Details** and enter in the field **Arguments:** the following:

            CXXFLAGS='-g -O0 -Wall -Wextra'
    4. To get faster builds, In the **Make** build step under **Details**, add `-j` to the field **Arguments**.
2. Click **Run** on the left,
    1. Under **Run configuration:** enter for **Executable:** the value `src/tools/.libs/hunspell` or `src/nuspell/nuspell`. (Notice the .libs in the first)
    4. Tick **Run in terminal** (ABSOLUTELY NECESSARY)
3. Below in the **Run environment** section, expand **Details**
    1. Click **Add**
    2. Set Variable to `LD_LIBRARY_PATH`
    3. Set Value to `<full path to project>/src/hunspell/.libs`. Eg. `/home/user/workspace/hunspell/src/hunspell/.libs`
4. Keep the new settings because during development you need debug builds very often. A practical addition is to set **Restore last session on startup** in the **Session Manager**. This will remember, amongst other this, the break points that have been set. Another pointer is to select **Always save files before build** in the **Save changes** dialog which appear when building.

# Visual Studio Code

Alternatively to QtCreator, you may use [Visual Studio Code](https://code.visualstudio.com/)

1. Install it
2. Open it and in it install the official C++ extension
3. Add the following configuration. In the root create folder `.vscode` with 3 files.

## .vscode/launch.json

```
{
	// Use IntelliSense to learn about possible attributes.
	// Hover to view descriptions of existing attributes.
	// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
	"version": "0.2.0",
	"configurations": [
		{
			"name": "(gdb) Launch",
			"type": "cppdbg",
			"request": "launch",
			"program": "${workspaceFolder}/src/tools/.libs/hunspell",
			"args": [],
			"stopAtEntry": true,
			"cwd": "${workspaceFolder}",
			"environment": [
				{
					"name": "LD_LIBRARY_PATH",
					"value": "${workspaceFolder}/src/hunspell/.libs"
				}
			],
			"externalConsole": true,
			"MIMode": "gdb",
			"setupCommands": [
				{
					"description": "Enable pretty-printing for gdb",
					"text": "-enable-pretty-printing",
					"ignoreFailures": true
				}
			]
		}
	]
}
```

## .vscode/settings.json

```
{
	"editor.tabSize": 8,
	"editor.insertSpaces": false
}
```

## .vscode/tasks.json

```
{
	// See https://go.microsoft.com/fwlink/?LinkId=733558
	// for the documentation about the tasks.json format
	"version": "2.0.0",
	"tasks": [
		{
			"label": "configure",
			"type": "shell",
			"command": "autoreconf -i && ./configure CXXFLAGS='-g -O0 -Wall -Wextra'",
			"group": "build",
			"problemMatcher": []
		},
		{
			"label": "make",
			"type": "shell",
			"command": "make -j",
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"problemMatcher": "$gcc"
		},
		{
			"label": "clean",
			"type": "shell",
			"command": "make -j clean",
			"group": "build",
			"problemMatcher": []
		},
		{
			"label": "test",
			"type": "shell",
			"command": "make -j check",
			"group": "test",
			"problemMatcher": []
		}
	]
}
```

# Resources

* Reference style
    * http://en.cppreference.com/w/cpp
    * [C++ standards](https://github.com/timsong-cpp/cppwp)
    * [C99 standard](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf)

* Tutorials
    * [CppCon 2014 video on fast data sructures](https://www.youtube.com/watch?v=fHNmRkzxHWs)
    * [CppCon 2015 video on measuring performance](https://www.youtube.com/watch?v=nXaxk27zwlk)
    * [CppCon 2014 video on Unicode in C++](https://www.youtube.com/watch?v=n0GK-9f4dl8)
    * [CppCon 2017 video on Unicode in C++](https://www.youtube.com/watch?v=ysh2B6ZgNXk)
    * [CppCon 2017 video on designing libraries with advanced C++ feautures](https://www.youtube.com/watch?v=WsUnnYEKPnI). Key point is "All problems in computer science can be solved by another level of indirection".
    * Wikibook [More C++ Idioms](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms), e.g. see pimpl

* Boost (C++ libraries)
    * https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries)
    * http://www.boost.org/doc/libs/1_66_0/
    * http://www.boost.org/doc/libs/1_66_0/libs/locale/
    * http://www.boost.org/doc/libs/1_66_0/doc/html/string_algo/

See also:
* C++, might also cover 11 and 14
    * https://en.wikipedia.org/wiki/C++
    * https://stackoverflow.com/questions/tagged/c%2b%2b
    * http://www.cpp.sh
    * http://codepad.org
    * https://ideone.com
* C++11, specifically
    * https://en.wikipedia.org/wiki/C%2B%2B11
    * https://stackoverflow.com/questions/tagged/c%2b%2b11
    * http://www.stroustrup.com/C++11FAQ.html
* C++14, specifically
    * https://en.wikipedia.org/wiki/C%2B%2B14
    * https://stackoverflow.com/questions/tagged/c%2b%2b14
* Qt Creator
    * https://stackoverflow.com/questions/tagged/qt-creator
