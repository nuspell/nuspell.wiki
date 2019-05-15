# Code style

* We should USE C++ standard library facilities as much as possible.
* We should AVOID C style code and C standard library as much as possible.
* Simply put, use std::vector, std::string, etc. instead `char *`,
  `mallocs`, etc.
    * `malloc()` makes sense only if later `realloc()` has to be used.
* Manual dynamic allocation is forbidden (no `new` and `malloc`), unless you
  can give formal proof that the allocation is always properly freed.
  If it must be used, it should be used in the pattern of RAII.
* Minimize dynamic allocation, e.g. use `resize()` or `reserve()` before doing
  some major work.
    * Do not construct objects inside loops. Construct them outside, and in the
    loops you can just clear their contents.
* Code size should be at least two times smaller than old Hunspell code.
  Maintainability/readability must be easier.
* Use pure functional methods (same input same output) where appropriate.

# Code formatting

Code formatting is based on the Linux kernel style with small modifications.
That means

* indent with tabs
* 1 tab = 8 spaces
* align with spaces
* Stroustrup brace style. Linux kernel is K&R, Stroustrup is very similar
  to K&R, it has new line after `else`. 
* 80 characters per line.
* Pointer and reference symbols (`*` and `&`) stick to the type, not to the
  name (this is different from Linux kernel style).

Clang format is used to enforce this. Run `./clang-format.sh` in the
relevant source directories before committing.

# API stability

- Attempts will be made to keep (source-level) backward compatibility of the API between major versions.
- API compatibility will be kept among minor versions.
- ABI compatibility will break between major versions and the soname will get updated.
- ABI compatibility will be kept among minor versions. 

# API docs using Doxygen

[Doxygen](https://en.wikipedia.org/wiki/Doxygen) is a documentation generator
which in the world of FOSS is an industry standard. It analyses the source code
and extends it with documentation found comments blocks. In order for Doxygen to
pick up documentation for e.g. methods is written as is seen in the next
trivial example:

    /*@
     * @brief Appends postfix to a word.
     *
     * @param word the word to which append the postfix.
     * @param posfix the postfix to append to the word.
     * @throws name_of_exception
     * @return The word with the postfix appended to it.
     */
    string append(string word, string postfix) {
            return word.append(postfix);
    }

Doxygen can be installed on Linux with `sudo apt install doxygen`.
Simply run in the root directory of this project `doxygen` and it will generate
documentation in `doxygen/html`.This can be viewed by opening in a web browser
`doxygen/html/index.html`.

# Analysing old Hunspell code

* Generate call graphs with Doxygen
    * Set Doxygen to index src/hunspell/*.cxx and *.hxx
    * set it to generate call graphs
    * re-run it
* [Sourcetrail](https://www.sourcetrail.com) is a handy tool to analyze the code
  of version 1.

# Exceptions

At the moment the following exceptions are thrown in Nuspell:

| Exception | Usage |
|-----------|-------|
| [std::ios_base::failure](http://www.cplusplus.com/reference/ios/ios_base/failure/) | when paths or files cannot be found, e.g. affix or dictionary file |

The description of an exception in a *what* should be a short description in English. This sentence does not start with a capital and does not end with a period. Preferably, the message is without any dynamic values or dynamic text. This format is also used by the standard library and is suitable for concatenation. Note that warnings and errors (printed to standard output) do begin with a capital and end with a period.

# Unit tests

All essential code can be developed and tested with unit testing. Unit tests are found in `tests/*_test.cxx` and are using the [Catch](https://github.com/catchorg/Catch2) test framework. Tests can be run with `make check` in the top-level or `tests` directory.

Additionally, the unit tests can be triggered by running `./ch.catch` in the `tests` directory. When this executable has been made in a debug build, it can also be used to debug the unit tests and the code  the tests are calling.

If the version of Catch needs to be increased, see the line defining `catch_url` in `tests/Makefile.am`.

# Test coverage

It is also possible to report on the code coverage from the perspective of the unit tests (`tests/*_test.cxx`) and the command line tests (`v1cmdline/*.{aff|dic|good|wrong|sug}). This helps to indicate which lines of code have not been covered by existing tests. A developer can generate a report in the following way.

In the top-level `Makefile.am`, add the following lines:

    @CODE_COVERAGE_RULES@
    CODE_COVERAGE_OUTPUT_FILE = coverage.info
    CODE_COVERAGE_OUTPUT_DIRECTORY = coverage
    CODE_COVERAGE_LCOV_OPTIONS = --no-external
    CODE_COVERAGE_IGNORE_PATTERN = "*.hpp" "*_test.cxx"
    CODE_COVERAGE_GENHTML_OPTIONS = --prefix $(abs_top_builddir)

The first two options remove version information in the output file and directory. The third option excludes all external files, such as standard library and Boost library. The fourth option excludes the files in the `tests` directory, i.e. the Catch related files. The last option strips the parent part of the build directory from the reports.

Then run:

    ./configure CXXFLAGS='-g -O0 -Wall -Wextra -Werror' --enable-code-coverage
    make -j clean
    make -j
    make -j check
    make -j code-coverage-capture

The local URL containing the code coverage report will be listed at the end of the output of the command for code coverage capture, e.g. `file:///home/username/workspace/nuspell/coverage/index.html`.

In order to exclude parts of a source file, use the following comments around the code that should be skipped in code coverage reporting:

    // LCOV_EXCL_START
    ...
    // LCOV_EXCL_STOP

# C++ Resources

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
    * http://www.boost.org/doc/libs/1_68_0/
    * http://www.boost.org/doc/libs/1_68_0/libs/locale/
    * http://www.boost.org/doc/libs/1_68_0/doc/html/string_algo/
