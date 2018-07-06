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

The issues that reflect these goals are tagged with the [milestone v2.0](../../milestone/2). As development goes, more of the opened issues will be moved to milestone v2.0.

# Technical Goals

* We should USE C++ standard library facilities as much as possible.
* We should AVOID C style code and C standard library as much as possible.
* Simply put, use `vector, string, map, unordered_map` instead `char *`, `mallocs`, custom written hash-tables etc.
    * `malloc()` makes sense only if later `realloc()` has to be used.
* Manual dynamic allocation is forbidden (no `new` and `malloc`), unless you can give formal proof that the allocation is always properly freed. If it must be used, it should be used in the pattern of RAII.
* Minimize dynamic allocation, e.g. use `resize()` or `reserve()` before doing some major work.
    * Do not construct objects inside loops. Construct them outside, and in the loops you can just clear their contents.
* Code size should be at least two times smaller. Maintainability/readability must be easier.
    * 80 characters per line.
    * Stroustrup brace style using clang-format.
    * 8 spaced tabs with actual TABS.
    * Use pure functional methods (same input same output) where appropriate.

# Version 2.1 Goals

* Provide plain text language sensitive text parsing to handle various punctuation in various languages.
    * This can allow abbreviations, English genitive (`'s`) and similar forms to be properly extracted from the text and be spell checked. For example, the parser should detect if the apostrophe is used in genitive form where it should not be ignored, or as a single quotation mark where it should be ignored (edge case 'Jones's').
    * Make the parser interactive, so a host application can add data char by char.
* Support for spell checking in multiple languages at the same time in the library. Use separate class.
    * In v1 the user manually selects a single language.
    * See bugs at Mozilla [69687](https://bugzilla.mozilla.org/show_bug.cgi?id=69687) [616108](https://bugzilla.mozilla.org/show_bug.cgi?id=616108) [676500](https://bugzilla.mozilla.org/show_bug.cgi?id=676500)

* Provide official language bindings for popular programming languages like Java, PHP, Python and C#.
    * This should ease the creation of web services.
    * Attempt to move all languages bindings to the nuspell organisation in GitHub to improve maintenance and timing of releases
* Investigate reporting more than only correct/incorrect. Some words are correct but often an error and should trigger a warning.
* Investigate optional additional information on errors and corrections such as url to official spelling rules
* Investigate optimization by means of n-grams for correction and suggestion ordering
* Investigate non-default caching
* Investigate ease of contributing personal dictionaries to upstream dictionary maintainers

# Road map

WBS, activity list, roadmap, time estimates etc. will be put in project management tool, and its file will be stored in a repository.

# Facilitating dictionary improvements

Could e.g. Firefox/Thunderbird add-on, Chrome/Chromium extension or LibreOffice/OpenOffice plugin ask the user four times per year which words from personal dictionary to contribute to which upstream dictionary maintainer?
