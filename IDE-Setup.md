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

# NEW SECTION QtCreator with CMake and git

**This section is under development**

Below are detailed instructions on how to setup QtCreator and start debugging and developing.

## Installation

Install all the packages needed to build Nuspell from the command line as is documented in [README.md](https://github.com/nuspell/nuspell/blob/master/README.md). For Ubuntu that is

    sudo apt-get install git g++ cmake libboost-locale-dev libicu-dev ronn

Make sure no old QtCreator settings or project files concerning Nuspell reside on your system. The following command can help with this.

    find ~/.???* -name '[Qq]t*'

Then, install QtCreator with

    sudo apt-get install qtcreator qtcreator-doc

## Importing

Make sure that `/home/YOURUSERNAME/workspace/nuspell` or whatever path is relevant is not yet existing. Start QtCreator with

    qtcreator

Choose `File / New File or Project...` or `Ctrl+N` and choose under `Import Project` the option `Git Clone`. For `Repository` fill out `https://github.com/nuspell/nuspell.git` and change `Path` to `/home/YOURUSERNAME/workspace`. This will clone the repository and set up the integration of it with QtCreator.

## Unit tests

Test if all works by build the project with `Ctrl+B`. In bottom left of the screen under the icon `nuspell Debug`, choose `unit_test` and run the test with `Ctrl+R` or clicking on the green play icon.

## Debug test

Click on the left side of the screen on the icon `Projects` and choose `Run`. For the `Run configuration` choose `nuspell-bin`. Add to `Command line arguments` the value `~/workspace/nuspell/AUTHORS`.

Clink on the left side on the icon `Edit` and open in the project tree the file `nuspell / src / nuspell / nuspell / dictionary.cxx`. Find the method `auto Dictionary::spell(` and set a break point on the first `if` by clicking once on the line number.

Start the debugger by clicking on the green icon with the bug on in on the left side of the screen. The debugger will start and pause on the break point. Hover the mouse over the input parameter `word` en the header of the method to see what the value is or see the contents of the variables in the watch pane on the right side of the screen. With `F5` the debugger can be continued.

Alternatively, run `~/workspace/build-nuspell-Desktop-Debug/src/nuspell/nuspell ~/workspace/nuspell/AUTHORS` from the command line.

## Development

Before starting to change code, choose `Tools / Git / Local Repository / Branches...` and on the right side of the screen all the branches will be visible. Right click on `Local Branches` and choose `Add..` in order to add a new branch to develop in.

## Settings

Under `File / Sessions / Manage...` check the option `Restore last session on startup` and choose `Close`.