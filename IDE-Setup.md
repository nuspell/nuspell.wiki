# Introduction

The static and shared library and the applications can be build using [autotools](https://www.gnu.org/software/automake/#documentation). Debugging can be done with [gdb](https://www.gnu.org/software/gdb/documentation/). However, some developers would like to work with an IDE. For Nuspell currently only the use of [Qt Creator](https://en.wikipedia.org/wiki/Qt_Creator) is supported/endorsed. This document describes how to install and configure this IDE to develop for Nuspell.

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
 9. Opening project, see below.

Optionally:

In order to start Qt Creator, it is useful to create a bash alias. Add to `~/.bash_aliases` the line:

    alias qtcreator='/opt/Qt/Tools/QtCreator/bin/qtcreator'

Activate this alias by running `. ~/.bash_aliases` so that simply typing `qtcreator` will start the IDE. With completion via `qtcr[Tab][Enter]` you will have the quickest way to start it.

After running Qt Creator, personal configuration files are stored in the folder `~/.config/QtProject`. If you mess things up, simply stop Qt Creator, remove that directory and start Qt Creator again and add your personal preferences again.

# Code style formatting

1. Go to `Tools > Options > C++` (on the left)
2. Click `Copy..` on the `Qt style` and name it `Linux kernel` and click `OK`
3. Click `Edit..`
4. Set:
    - `Tab polity`: `Tabs Only`
    - `Tab size`: `8`
    - `Indent size`: `8`
    - `Align continuation lines`: `White Spaces`
6. Open Tab `Alignment`
    - Disable `Add extra padding to conditions if they would align to the next line`
7. Click `OK`
8. Go to `Tools > Options > Beautifier`
9. Tick `Enable auto format on save` and select for  `Tool`: `Clang Format`
10. Go to tab `Clang Format`.
11. Select for `Use predefined style`: `File`.
12. Click `OK`

Alternatively import the style as described in https://github.com/PanderMusubi/linux-kernel-code-style-formatters.

# Opening project

First, run on the command line in the top-level directory of nuspell:

    autoreconf -vfi
    ./configure --with-warnings CXXFLAGS='-g -O0 -Wall -Wextra -Werror'
    make clean
    make -j

then open in Qt Creator via `Open File or Project… Ctrl+o` the file `Makefile.am`. Running commands is needed to generate the necessary configuration and project files for Qt Creator.

# Debugging 

1.  Enable debug builds:
    1. Click **Projects** on the left bar
    2. Click **Build** on the left
    3. In the **Configure** build step click to expand **Details** and enter in the field **Arguments:** the following:

            CXXFLAGS='-g -O0 -Wall -Wextra -Werror'
    4. To get faster builds, In the **Make** build step under **Details**, add `-j` to the field **Arguments**.
2. Click **Run** on the left,
    1. Under **Run configuration:** enter for **Executable:** the value `src/nuspell/nuspell` or `src/tools/hunspell`.
    4. Tick **Run in terminal** (ABSOLUTELY NECESSARY)
3. Optionally, only if you bild as shared library (currently disabled) below in the **Run environment** section, expand **Details**
    1. Click **Add**
    2. Set Variable to `LD_LIBRARY_PATH`
    3. Set Value to `<full path to project>/src/nuspell/.libs`. Eg. `/home/user/workspace/hunspell/src/nuspell/.libs`
4. Keep the new settings because during development you need debug builds very often. A practical addition is to set **Restore last session on startup** in the **Session Manager**. This will remember, amongst other this, the break points that have been set. Another pointer is to select **Always save files before build** in the **Save changes** dialog which appear when building.

# Committing

Before committing via git, make sure you run `./clang-format.sh` in `src/nuspell` and/or `tests` directories if you have made any changes to those directories.

# Migrating

In QtCreater, one can make run definitions in order to test and debug software. Sometimes a developer might move to another machine or might throw away the development directory and create a new one with `git clone`. For both situations, not that any run definition created is stored in a file called `Makefile.am.user` in the top-level `nuspell` directory. Make sure to backup important data and QtCreater has been closed before overwriting this file.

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
