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
 5. Enable the plugin **ClangFormat** from the menu **Help > About Plugins...**. (If the plugin is missing, you are using version older than 4.9).
 6. Restart the IDE.
 7. Go to **Tools > Options > C++**
 8. Select **Format edited code on file save**

Start your IDE from the start-menu.

# Opening project

Just open the file `CMakeLists.txt` with the standard option under the menu **File > Open File or Project...**.

# Further Documentation

 For a quick guide click the menus **Help > UI Tour...**. For detailed docs about the IDE see here https://doc.qt.io/qtcreator/