This page provides examples of how to use the software library of Nuspell in other software. At the moment, only the usage in C++ on Debian and Ubuntu is described. Feel free to submit more documentation.


# Prerequisites

First, install the development files. Installing the package `libnuspell-dev` is the most common way.


# Documentation

Installing the development files will inform you what version of Nuspell you are about to use. Please, read the [CHANGELOG.md](https://github.com/nuspell/nuspell/blob/master/CHANGELOG.md) and other release documentation before starting to code. See also [[Enchant integration]] and [[Firefox integration]] for more specific details and commands.


# Build system


## Automake

For the Automake build system, add to your `configure.ac` this line:

    YOURSOFT_CHECK_PKG_CONFIG_PROVIDER([nuspell], [NUSPELL])

And the following needs to be added to your `Makefile.am`:

    if WITH_NUSPELL
    yoursoft_LTLIBRARIES += yoursoft_nuspell.la
    endif
    yoursoft_nuspell_la_CXXFLAGS = $(AM_CXXFLAGS) $(NUSPELL_CFLAGS) -std=c++17
    yoursoft_nuspell_la_LIBADD = $(NUSPELL_LIBS)
    yoursoft_nuspell_la_SOURCES = yoursoft_nuspell.cpp

Only add `-std=c++17` when you are not building for C++17, but an older version of C++.


# Implementing


## Including

In your C++ file, add the following lines for including Nuspell:

    #include <nuspell/dictionary.hxx>
    #include <nuspell/finder.hxx>
    using namespace nuspell;


## Finding dictionaries

Dictionaries installed on your system or on the system of your end-user can be searched and found with the following code:

    auto nuspell_finder = nuspell::Finder::search_all_dirs_for_dicts();
    auto nuspell_paths = nuspell_finder.get_dir_paths();

We strongly recommend that you do not write your own software for searching and finding installed dictionaries. The methods provided by Nuspell support many operating systems and dictionary locations.


## Loading dictionary

From the found paths now a dictionary can be loaded with:

    Dictionary nuspell;
    try {
        nuspell = nuspell::Dictionary::load_from_path(path);
    } catch (const std::runtime_error& e) {
        // your error handling goes here
    }

Of course, searching, finding and loading dictionaries should be done as little as possible.


## Spell checking

The following C++ code will return a boolean of value true the supplied word is spelled correctly:

    auto word = string("word");
    auto correct = nuspell.spell(word);

Spell checking is done on a word by word basis and each time the spell checker is agnostic of the context of the word. When checking text containing more than one word, several possibilities exist how to handle this. Examples for this will be added here soon.


## Suggestions

To get a list of suggestions for a word, use the following:

    auto suggestions = vector<string>();
    nuspell.suggest(word, suggestions);


# Attribution

Before shipping your software, make sure the license of Nuspell is respected and proper attribution is done.