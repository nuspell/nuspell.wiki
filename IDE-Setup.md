# Introduction

You can use any IDE that has support for CMake. For Nuspell, [Qt Creator](https://en.wikipedia.org/wiki/Qt_Creator) is recommended. This document describes how to install and configure this IDE to develop for Nuspell.

# Install and configure

 1. [Download the installer for Qt Creator](https://www.qt.io/download) by choosing "Go open source".
 2. After downloading, open Terminal and do:

        cd ~/Downloads
        chmod +x qt-unified-linux-x64-online.run
        ./qt-unified-linux-x64-online.run
 3. Click next bunch of times.
 4. Run QtCreator
 5. Enable the plugin ClangFormat from the menu **Help > About Plugins...**.
 6. Restart the IDE.
 7. Go to **Tools > Options > C++**
 8. Select **Format on Save**

Optionally:

In order to start Qt Creator, it is useful to create a bash alias. Add to `~/.bash_aliases` the line:

    alias qtcreator='~/Qt/Tools/QtCreator/bin/qtcreator'

Activate this alias by running `. ~/.bash_aliases` so that simply typing `qtcreator` will start the IDE. With completion via `qtcr[Tab][Enter]` you will have the quickest way to start it.

After running Qt Creator, personal configuration files are stored in the folder `~/.config/QtProject`. If you mess things up, simply stop Qt Creator, remove that directory and start Qt Creator again and add your personal preferences again.

# Opening project

Just open the file CMakeLists.txt

# Committing

Before committing via git, make sure you run `./clang-format.sh` in `src/nuspell` and/or `tests` directories if you have made any changes to those directories.