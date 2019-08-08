# Code style

* Use C++ standard library facilities as much as possible.
* Avoid C style code and C standard library as much as possible.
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
* Use iterator arithmetic and/or subscript operator instead of pointer arithmetic,
  and get the pointers at last minute when pointer are required.
  Debug builds can catch errors easily.

<!-- end list -->

    string s = "abcd";
    auto ptr1 = &s[i];         // good
    auto ptr2 = s.c_str() + i; // bad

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
