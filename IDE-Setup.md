# 1 Introduction

You can use any IDE that has support for CMake. For Nuspell, [Qt Creator](https://en.wikipedia.org/wiki/Qt_Creator) is recommended. This document describes how to install and configure this IDE to develop for Nuspell.

# 2 Installation

On Ubuntu install the package `qtcreator`. For offline documentation, also install the package `qtcreator-doc`. Alternatively, [download](https://www.qt.io/download) the IDE at Qt by choosing "Open Source".

Note that Qt Creator stores personal configuration files in the folder `~/.config/QtProject`. When upgrading a major version of Qt Creator, this might need to be cleared if any version problems arise.

# 3 Configuration

After starting Qt Creator, go to `Help / About Plugins...` and enable `ClangFormat` under the section `C++`. Choose `Close` and restart the IDE. Then, under `Tools / Options...` select the section `C++` and check `Format on Save`.

# 4 Opening project

Just open the file `CMakeLists.txt`

# 5 Opening project with git integration

Below is a more detailed description for opening the project and setting up git at the same time. It is aimed at people with less experience with Qt Creator and/or Nuspell development.

## 5.1 Installation

Besides installing and configuring Qt Creator as described above, install on Ubuntu also the packages `git g++ cmake libboost-locale-dev libicu-dev ronn`. To be sure that no old Qt Creator configuration files concerning Nuspell are on your systems, see the result of `find ~/.???* -name '[Qq]t*'`

## 5.2 Importing

Make sure that `/home/YOURUSERNAME/workspace/nuspell` or whatever path is relevant is not yet existing. Start QtCreator and choose `File / New File or Project...` or `Ctrl+N` and choose under `Import Project` the option `Git Clone`. For `Repository` fill out `https://github.com/nuspell/nuspell.git` and change `Path` to `/home/YOURUSERNAME/workspace`. This will clone the repository and set up the integration of it with QtCreator.

## 5.3 Unit tests

Test if all works by build the project with `Ctrl+B`. In bottom left of the screen under the icon `nuspell Debug`, choose `unit_test` and run the test with `Ctrl+R` or clicking on the green play icon.

## 5.4 Debug test

Click on the left side of the screen on the icon `Projects` and choose `Run`. For the `Run configuration` choose `nuspell-bin`. Add to `Command line arguments` the value `~/workspace/nuspell/AUTHORS`.

Clink on the left side on the icon `Edit` and open in the project tree the file `nuspell / src / nuspell / nuspell / dictionary.cxx`. Find the method `auto Dictionary::spell(` and set a break point on the first `if` by clicking once on the line number.

Start the debugger by clicking on the green icon with the bug on in on the left side of the screen. The debugger will start and pause on the break point. Hover the mouse over the input parameter `word` en the header of the method to see what the value is or see the contents of the variables in the watch pane on the right side of the screen. With `F5` the debugger can be continued.

Alternatively, run `~/workspace/build-nuspell-Desktop-Debug/src/nuspell/nuspell ~/workspace/nuspell/AUTHORS` from the command line.

## 5.5 Development

Before starting to change code, choose `Tools / Git / Local Repository / Branches...` and on the right side of the screen all the branches will be visible. Right click on `Local Branches` and choose `Add..` in order to add a new branch to develop in.

## 5.6 Settings

Under `File / Sessions / Manage...` check the option `Restore last session on startup` and choose `Close`.