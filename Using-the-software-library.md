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

If you are using other build system, you can link this library with the help of [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/). The build-systems Autotools and Meson directly support this tool. Pkg-config also helps to link to libraries when one is directly invoking the compiler on the command line, like in this example:

    g++ example.cxx -std=c++17 $(pkg-config --cflags --libs nuspell)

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

Spell checking is done on a word by word basis and each time the spell checker is agnostic of the context of the word. When you are checking text, you need to split the text to words and call Nuspell functions word by word. The recommended way to get the words of a text is [Unicode text segmentation](https://www.unicode.org/reports/tr29/) which is already implemented in [ICU](http://userguide.icu-project.org/boundaryanalysis), [QT](https://doc.qt.io/qt-5//qtextboundaryfinder.html) and [Boost::Locale](https://www.boost.org/doc/libs/1_72_0/libs/locale/doc/html/boundary_analysys.html) (internally uses ICU). 

## Suggestions

To get a list of suggestions for a word, use the following:

    auto suggestions = vector<string>();
    dict.suggest(word, suggestions);

## Examples

Bellow follows a simple example with simple splitting on white space.

```cpp
#include <iostream>
#include <nuspell/dictionary.hxx>
#include <nuspell/finder.hxx>

using namespace std;

int main()
{
	auto dict_finder = nuspell::Finder::search_all_dirs_for_dicts();
	auto path = dict_finder.get_dictionary_path("en_US");

	auto dict = nuspell::Dictionary::load_from_path(path);

	auto word = string();
	auto sugs = vector<string>();
	while (cin >> word) {
		if (dict.spell(word)) {
			cout << "Word \"" << word << "\" is ok.\n";
			continue;
		}

		cout << "Word \"" << word << "\" is incorrect.\n";
		dict.suggest(word, sugs);
		if (sugs.empty())
			continue;
		cout << "  Suggestions are: ";
		for (auto& sug : sugs)
			cout << sug << ' ';
		cout << '\n';
	}
}
``` 

Example of using Unicode segmentation can be found in the file `src/nuspell/main.cxx` in the function `segment_loop()`.

# 4. Attribution

Before shipping your software, make sure the license of Nuspell is respected and proper attribution is done.
