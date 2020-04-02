This page provides examples of how to use the software library of Nuspell in other software. At the moment, only the usage in C++ on Debian and Ubuntu is described. Feel free to submit more documentation.

# 1. Installation

First, install the development files. Installing the package `libnuspell-dev` is the most common way.

# 2. Linking

Use `find_package()` for linking in CMake. An example is:

```cmake
find_package(Nuspell)
add_executable(myprogram main.cpp)
target_link_libraries(myprogram Nuspell::nuspell)
```
That is all.

If you are using other build system that supports pkg-config, you can link this library with the help of [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/). Such build-systems are Autotools and Meson. Pkg-config also helps to link to libraries when one is directly invoking the compiler on the command line, like in this example:

    g++ example.cxx $(pkg-config --cflags --libs nuspell)

# 3. Implementing

## Including

In your C++ file, add the following lines for including Nuspell:

    #include <nuspell/dictionary.hxx>
    #include <nuspell/finder.hxx>

## Finding dictionaries

Dictionaries installed on your system or on the system of your end-user can be searched and found with the following code:

    auto dict_finder = nuspell::Finder::search_all_dirs_for_dicts();
    auto path = dict_finder.get_dictionary_path("en_US");

We strongly recommend that you do not write your own software for searching and finding installed dictionaries. The methods provided by Nuspell support many operating systems and dictionary locations. To get a list of all available dictionaries, use:

    auto dict_list = dict_finder.get_dictionaries();

## Loading dictionary

From the found paths now a dictionary can be loaded with:

    auto dict = nuspell::Dictionary::load_from_path(path);

Of course, searching, finding and loading dictionaries should be done as little as possible.

## Spell checking

The following C++ code will return a boolean of value true the supplied word is spelled correctly:

    auto word = string("word");
    auto correct = dict.spell(word);

Spell checking is done on a word by word basis and each time the spell checker is agnostic of the context of the word. When checking text containing more than one word, several possibilities exist how to handle this. Examples for this will be added here soon.

## Suggestions

To get a list of suggestions for a word, use the following:

    auto suggestions = vector<string>();
    dict.suggest(word, suggestions);

# 4. Attribution

Before shipping your software, make sure the license of Nuspell is respected and proper attribution is done.
