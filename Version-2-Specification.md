That aim for Nuspell (originally planned as Hunspell 2.0) is to recreate the most common functionality in Hunspell 1, and that is detection and correction of spelling errors.

The second aim is to create code that is shorter, more readable, more maintainable, faster in execution and should fix some common pitfalls that arose using Hunspell 1. Nuspell should not add major new functionality, instead it should be a good base for new functionality in future versions. Version 1.x got to a point where it is very hard to add new functionalities.

More rarely used features in v1 like stemming and morphological analysis will be left out of this project.

# Goals

The goals for version 2 are:

* Almost full compatibility with version 1, in particular:
    * All previous dictionaries should load (MVP v2.0)
    * Method `spell()` should be fully compatible, including affixes and compounding (MVP v2.0)
    * Method `suggest()` should generally be compatible, it can be improved. (MVP v2.0)
    * Personal dictionaries (MVP v2.0)
    * Functions `stem()`, `analyze()` and `generate()` left for future version.
    * Support for zipped and encrypted dictionaries will be dropped.
* Code readability and maintainability has become problematic in v1. For v2 only modern C++ 11/14 will be used. Public C interface will be still provided.
    * The modernization of the code will also improve security (less pointers, more standard library objects). Modern C++ 11 and C++ 14 with constraint like those [noted bellow](#technical-goals) will lead to a very secure code.
* Performance will be greater than any previous version. Mainly suggestions needs speed up of preferably 4x, could be achieved with multi-threaded parallelism.
* Leaner Unicode support.
    * The public interface should accept both [UTF-16](https://en.wikipedia.org/wiki/UTF-16), [UTF-8](https://en.wikipedia.org/wiki/UTF-8) and single byte encoded strings.
    * Full [Unicode](https://en.wikipedia.org/wiki/Unicode) range should be supported. V1 supports only BMP.
* Dictionary searching in the common locations (e.g., `/usr/share/hunspell`).
    * The host application should be able to get a list of all available dictionaries and should be able to load one of them by index or by language tag.
* Better testing framework for:
    * performance testing
    * regression testing
    * unit testing
    * security testing (inserting unexpected binary input and attempted buffer overruns)
* New command line tool with different name will be made without parsers of various formats (HTML, XML, ODF).
    * The old command line tool will be kept.
* Community building:
    * Contacts with popular users of the library like Mozilla, Google Chrome, LibreOffice and Language Tool.
    * Ease the integration of the library in those products.
    * Contacts with dictionary developers.
    * Attracting new contributors.

# Road map

WBS, activity list, roadmap, time estimates etc. will be put in project management tool, and its file will be stored in a repository.

# Observations

Suggestions can be improved by using word frequencies, character frequencies and n-grams. This data can improve algorithms in the order of constructing suggestions, trying more frequently occurring characters, words or parts of first first. Also, dictionary maintainers could speed up the finding of suggestions by the order they present of TRY, REP and MAP data, if the application explicitly supports this.

The use of Boost locales and ICU Unicode data improves language specific character classification for lowercase, uppercase and numerical details and removing the need of an own implementation for this. Following these standards increases maintainability and language support as set out by organisations such as Unicode Consortium. Also parsing of running texts, regarding the segmentation of words, is helped by this. This improves spell checking and subsequent generation of suggestions.