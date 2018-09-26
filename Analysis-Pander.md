**THIS IS WORK IN PROGRESS**

*THIS IS WORK IN PROGRESS, the order is temporarily and the content needs another overhaul and to be extended a lot*

See also files in the `docs` directory.



# 0 TODOs

1. improve testing for numbers
2. report and handle invalid internal states
3. investigate wordchars is used after all
4. discuss setting locale according to affix loading
5. omit special casting letters, note dotted i for crh is not supported by boost
6. note where to use using boost::locale::fold_case https://www.w3.org/International/wiki/Case_folding
7. add to doc https://github.com/boostorg/locale/blob/develop/examples/conversions.cpp
8. https://github.com/boostorg/locale/blob/develop/examples/boundary.cpp
9. https://github.com/boostorg/locale/blob/develop/examples/hello.cpp
10. not passing locale https://github.com/boostorg/locale/blob/develop/test/test_convert.cpp https://github.com/boostorg/locale/blob/develop/test/test_generator.cpp
11. bug dotted i https://github.com/boostorg/locale/blob/develop/test/test_std_convert.cpp
12. check all boost::trim_right_if etc for use locale
13. https://theboostcpplibraries.com/boost.stringalgorithms split
14. boost regex https://theboostcpplibraries.com/boost.stringalgorithms
15. feature request boost TEST_CASE("boost locale has icu", "[locale_utils]")
16. can you get a std::locale from boost::locale?

// works only if a locale has been generated on the operating system
// list all locales `$ locale -a` and interpret UTF-8 for utf8
// generate a locale with `$ sudo locale-gen "de_DE.UTF-8"`
// update system for new locales `$ sudo dpkg-reconfigure locales`

# 1 Affix entries

[AffixMgr](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx) and [AffEntry](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affentry.cxx)


## 1.1 Add prefix to a word

Adds a prefix in front of a word when condition is met, possibly with stripping at front of word.


### 1.1.2 Usage

[`PfxEntry::add`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affentry.cxx#L98) is called in `AffixMgr::expand_rootword` from:
1. [handle cross products of prefixes and suffixes](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3396)
2. [handle pure prefixes](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3428)


### 1.1.3 Preconditions

1. The prefix entry has been initialized with a condition string, a strip string and an append string.
2. A word to append the prefix to has been provided.


### 1.1.4 Algorithm

If certain conditions are met, then a stripped version of the word with the prefix appended before it is returned.

The conditions needed are all of the following:
1. either or:
    1. the length of the provided word is greater than the length of the strip string
    2. the provided word has zero length and `TODO->get_fullstrip()`
2. the length of the provided word is greater or equal to the number of conditions
3. word matches for the condition via `test_condition()`
4. either or:
    1. nothing is to be stripped (the strip string is empty)
    2. the provided word starts with the strip string


## 1.2 Test prefix condition

Test if a word start with a certain condition that may have a simple regex.


### 1.2.1 Usage

`PfxEntry::test_condition` is called by `PfxEntry::add`


### 1.2.2 Preconditions

1. The prefix entry has been initialized with a condition string, a strip string and an append string.
2. A word to append the prefix to has been provided.


### 1.2.3 Algorithm

Iterate with a dynamic step size through the condition according and related subsequent character in the word with the following actions:
1. If the current character of the condition is a simple character, then a single character is the size of the step to take.
2. If the current character is the beginning of a simple regex group `[`, then also use the following characters until the character `]` for this step. If the content of the group starts with a regex negation character `^`, then the matching of the entire group is inverted.
3. If the current character is the beginning of a simple regex negation `^`, then also use only the next character for this step.
4. If the corresponding character of the word matches, then continue to the next step.
5. If it doesn't match, then return `false` and stop the algorithm.
6. If all steps of the condition have matched, then return `true` and stop the algorithm.

### 1.2.4 Questions

1. Only in the file `/usr/share/hunspell/pt_PT.aff` is a group with two negations, see:

    `SFX X er a [^cug^-]er +P=3,N=s,T=i`

 Should that be written as `[^cug-]er`? Note that `-` has no special meaning when used in conditions. If this is unwanted, should a warning be generated?
2. In over 300 `SFX` entries found in approximately 10 different affix files, a group condition is used with only one character. How is this different from a condition that does not have a group? Compare `[e]` with `e` and `[a]a` with `aa`. Probably `[e]` and `[a]a` should be properly written as `e` and `aa`, not? Or should this be interpreted as (in more formal regex style) `e?` and `a?a`? If this is unwanted, should a warning be generated?



# 2 Hunspell library

[`HunspellImpl`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx)


## 2.1 Clean a word

Returns a cleaned version of a word by removing any leading spaces and trailing periods. It also returns the count the removed trailing periods and the capitalization type of the cleaned word.


### 2.1.1 Usage

[`HunspellImpl::cleanword2`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L176) is called from:
1. [`HunspellImpl::spell`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L389)
2. [`HunspellImpl::suggest`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L810)
3. [`HunspellImpl::analyze`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L1286)


### 2.1.2 Preconditions

1. output parameter string `dest` for result
2. input parameter string `src` with word to clean
3. output parameter integer `captype` for capitalization type
4. output parameter integer `abbrev` for abbreviation


### 2.1.3 Algorithm

1. Clear `dest`
2. Make copy of `src` called `q`
2. Strip leading spaces ` ` and trailing periods `.` from `q`. Number of trailing periods is stored in `abbrev`.
3. If `q` is empty string then set `NOCAP` for `captype`, return `0` and stop algorithm.
4. Remaining string in `q` is copied to `dest`.
5. Set capitalization type in `captype` by calling method `get_captype`.
6. Return length of `dest` and stop algorithm.


## 2.2 Check spelling

Checks spelling for a word by using the following steps:
1. If the length of a word exceeds the maximum, the spelling is incorrect.
2. After input conversions have been applied, the word is cleaned and some details are set such as length, capitalization type and if trailing periods were removed. The spelling is correct if:
    1. the result is an empty word
    2. the hash manager is empty
    3. the result consists of only numerals
3. The spelling is checked according to the capitalization type. This may result in finding a matching hash entry, but different search methods are used for capitalization is:
    1. none, only lower case
    2. only initial character upper case
    3. all characters are in upper case
    4. lower camel case
    5. upper camel case
4. This might result in incorrect spelling when the warnings are checked for this hash entry.
5. If applying the break patters result in more than ten breaks then the spelling is incorrect. Otherwise, recursively check the spelling for each part and combine and return correctness of the spelling. At the end of all these steps the default is incorrect spelling.


### 2.2.1 Usage

[`HunspellImpl::spell`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L356) is called from:
1. method [`check`](https://github.com/hunspell/hunspell/blob/master/src/tools/hunspell.cxx#L572) at two places for a token (word) with some apostrophe preprocessing.


### 2.2.2 Preconditions

1. The maximum word length `MAXWORDLEN` must be set to 100.
2. Input parameter string called `word` must be presented.
3. I/O parameter integer pointer called `info` must exist.
4. I/O parameter string pointer called `root` must exist.
5. Member variable `wordbreak` may be initialized by affix manager via method `AffixMgr::parse_breaktable`.


### 2.2.3 Algorithm

1. I/O parameter `info` must (if needed) be created and reset.
2. If length of `word` is greater or equal than `MAXWORDLEN` then return `false` and stop algorithm.¹
3. Initialize:
    * capitalization type `captype` to `NO_CAP`
    * abbreviation `abbv` to `0`
    * `word length` to `0`
    * string? case? word `scw` to empty string
4. If affix manager has input conversion then:
    1. get the replacement list for the input conversion
    2. apply the input conversion to `word` as with method [`RepList::conv`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx#L124)
5. if input conversion has taken place and is different from `word` then call method `cleanword2` on the converted version of `word`, called `wspace`
6. Else, call method `cleanword2` on the `word`
7. method `cleanword2` will set `scw` with cleaned string, `captype` with capitalization type and `abbv` with number trailing periods.
8. If library has been build for Mozilla client (via macro `MOZILLA_CLIENT`) then set `abbv` to `1`
9. If length of `scw` is `0` or hash manager is empty then return `true` and stop algorithm.
10. If `root` has a value, clear it.²
11. If `scw` consists of only numbers then set number state `nstate` to `NNUM`.³
12. Else, if `scw` contains two consecutive commas, periods or dashes them set `nstate` to `NSEP`.⁴
13. Else, set `nstate` to `NBEGIN`
14. If `nstate` is `NNUM` then return `true` and stop algorithm.
15. If `captype` is `HUHCAP` then do nothing extra.
16. If `captype` is `HUHCAP` or `HUHINITCAP` then add `SPELL_ORIGCAP` flag to `info`.
17. If `captype` is `HUHCAP`, `HUHINITCAP` or `NOCAP` then:⁵
    1. call method `HunspellImp::checkword` with `scw`, `info` and `root` and store result in hash entry `root value`
    2. if `abbv` greater than `0` and `root value` has a value then call method `HunspellImp::checkword` for `scw` with a period `.` appended to it and store result in `root value`
18. Else, if `captype` is `ALLCAP` then:⁵
    1. add `SPELL_ORIGCAP` flag to `info`
    2. TODO (have to copy from handwritten notes)
    2. TODO
    2. TODO
    2. TODO
19. Else, if `captype` is `INITCAP` then:⁵
    1. TODO handle special capitalization dotted I
    2. add `SPELL_ORIGCAP` flag to `info`
    3. TODO (have to copy from handwritten notes)
    4. TODO
    5. TODO
    6. TODO
20. If `root value` has a value then: (handle possible warnings)
    1. TODO (have to copy from handwritten notes)
    1. TODO
    1. TODO
    1. TODO
    1. TODO
21. If `wordbreak` contains patterns and `info` does not have `SPELL_FORBIDDEN` then: (recursively breaking at break points)⁶
    1. initalize integer number of breaks `nbr` to `0` and integer word length `word length` to the length of string `scw`
    2. set `nbr` to total of all `wordbreak` patterns occur each in `scw` 
    3. if `nbr` is greater or equal to `10` then return false and stop algorithm 
    4. TODO (have to copy from handwritten notes)
    5. TODO
    6. TODO
    7. TODO
    8. TODO
22. Return `false` and stop algorithm.

Note 1: here is also something about XML and UTF-8 which is not documented here.

Note 2: for spell checking `root` is not given. TODO where is it passed with a value?

Note 3: this could be extended later to more numerical characters such as superscript numerals, subscript numerals, Roman numerals, etc.

Note 4: this could be extended later to more separators such as pairs of n-dashes, m-dashes, ellipses, etc. TODO Any examples of where this value is used later on?

Note 5: implementation in switch has some specific breaks, grouping `HUHCAP`, `HUHINITCAP` and `NOCAP` and separating `ALLCAP` and `INITCAP`, where `ALLCAP` might (no idea what example) not encounter a break and fall to `INITCAP`.

Note 6: support for 48 languages uses the default. Another 32 languages use one to four break patterns, usually consisting of a single character such as `-`, `–` or `.`. Some 7 of those also use `^` and `$`. Only Brazilian Portuguese has more elaborate patterns and uses 64 patterns with prefixes and suffixes.

Extra: define better names for `enum { NBEGIN, NNUM, NSEP }`.


## 2.3 Check a word

[`HunspellImp::checkword`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L644)


### 2.3.1 Usage

1. multiple places in method `HunspellImpl::spell`
2. in method `HunspellImpl::spellsharps`
3. two places in method `HunspellImpl::suggest`
4. two places in method `HunspellImpl::analyze`


### 2.3.2 Preconditions

1. input parameter string `w` is the word to be checked
2. I/O parameter integer pointer called `info` must exist for storage and retrieval of information on the word `w`.
3. I/O parameter string pointer called `root` must exist which might contain root of the word `w`.
4. affix file may have option `IGNORE`.¹
5. member variable integer `complexprefixes` may have default value `0`.²

Note 1: ignored characters might have been altered changed in (TODO investigate when):
1. https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L4576
2. https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L4612

Note 2: TODO investigate when otherwise


### 2.3.3 Algorithm

1. Initialization of local variables.
2. Process ignore characters. If no characters remain, return NULL and stop algorithm.
3. Support complex prefixes.
4. Look up corresponding hash entry for word in hash table.
    1. If entry in hash table is forbidden word, then update `info`, consider dash for suggestions, return NULL and stop algorithm.
    2. Try to find homonym based on need for affix, only in compound or only uppercase word.
    3. If no affix entry has been found, then search for hash entry with affixes after attempting stripping affixes first and while searching considering compound restrictions and only upper case. If entry in hash table meanwhile has been found and is forbidden word, then update `info`, return NULL and stop algorithm. If root has been defined, process root word for hash entry. If meanwhile no affix entry has been found, then check for compound word. Process root word for compound hash entry and update `info`.
7. Return affix entry and stop algorithm.


**TODO: all below is in progress**


2. If no incharacters are 
Removed characters which are to be ignored. If an empty string remains, then return NULL and stop algorithm. Else, oif `word` refers to 
3. If complex prefixes is requested, then copy 
    1. if buffer is to be sued, theneh`w2` is
    2.
4.
5.


1. Initialize:
    1. boolean `usebuffer` to `false` (TODO where is this buffer for?)
    2. empty string `w2`
    3. NULL char pointer `word`
    4. integer `len` for word length
2. If affix manager has `ignoredchacters` then
    1. copy `w` to `w2` and remove ignored characters
    2. copy `w2` to `word`
    3. set `usebuffer` to `true`
3. Else, `word` is an unaltered copy of `w`
4. Store length of `word` in `len`
5. If `complexprefixes` is not `0` then:
    1. if `usebuffer` is false then
        1. copy `word` to `w2`
        2. set `usebuffer` to `true`
        3. call method `reverseword` on `w2` reversing the content
6. If `usebuffer` is `true` then set `word` to `w2`.
7. Iterate over all hash managers until a hash manager entry is found:
    1. TODO (have to copy from handwritten notes)
    1. TODO
    1. TODO
    1. TODO
    1. TODO
    1. TODO
11. If no hash manager entry found and affix manager exists then (check with affixes):
    1. TODO (have to copy from handwritten notes)
    1. TODO
    1. TODO
    1. TODO
    1. TODO
    1. TODO
15. Return hash manager entry and stop algorithm.


## 2.4 Spelling information `info`


### 2.4.1 Usage

Spelling information is used in:
1. TODO


### 2.4.2 Preconditions

Spelling information may have any of the following statuses:
* none
* `SPELL_ALLCAP` when TODO
* `SPELL_NOCAP` when TODO
* `SPELL_INITCAP` when TODO
* `SPELL_ORIGCAP` when TODO
* `SPELL_WARN` when TODO


## 2.5 Conversion `conv`


### 2.5.1 Usage

Spell checking is called in:
1. method TODO


### 2.5.2 Preconditions
1. TODO


### 2.5.3 Algorithm

1. TODO
1. TODO
1. TODO



# 3 Replacement list

[`RepList`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx)


## 3.1 Adding pattern to replacement list

[`RepList::add`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx#L78)


### 3.1.1 Usage

Only called from method [`AffixMgr::parse_convtable`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3833).


### 3.1.2 Preconditions

1. A `replist` has been constructed.
2. A string with input pattern `in_pat1` is provided.
3. A string with (destination) pattern `pat2` is provided.

Type of an input pattern must have one value of:
1. `0` when input pattern shall not have any underscores. Documentation mentions `med`.
2. `1` when input pattern shall have at least an underscore as the first character but no underscore in the last character. Documentation mentions `ini` referring to _initial_.
3. `2` when input pattern shall have at least an underscore as the last character but no underscore in the first character. Documentation mentions `fin` referring to _final_.
4. `3` when string pattern shall have at least an underscore as the first and the last character. Documentation mentions `isol`.

Note: this is, according to my research always `0` and could be refactored. If anyone has examples of real-life usage, please add this information here.


### 3.1.3 Algorithm

1. If there is no (more) pattern storage (left) or at least one of the two patters is empty then return `1` and stop algorithm.
2. Type `type` is set to `0` and copy `in_pat` to `pat1`.
3. If `in_pat1` starts with underscore `_` then remove the first character from `pat1` and set `type` to `1`.¹
4. If `pat1` is not empty and its last characters is an underscore `_` then add `2` to `type` and remove the last character from `pat1`.¹
5. Replace each remaining occurrence of underscore `_` in `pat1` with a space ` `.¹
6. Find index of `pat1` in `replist`.
7. If index is greater than `0` and the pattern for this index matches exactly (meaning the input pattern is already used) then:
    1. Overwrite the stored pattern for entry `pat1` in `replist` with `pat2`. Note that it is stored under the proper `info` subindex.¹
    2. Replace all underscores `_` in the stored version of `pat2` with spaces.
    3. Return 0 and stop algorithm.
8. Else, create a new replacement entry `r`.
9. If creation of `r` fails then return 1 and stop algorithm.
10. Add `pat1` and `pat2` to `r`.
11. Replace all underscores `_` in the stored version of `pat2` with spaces.
12. Add `r` to the end of `replist`.
13. Resort the `replist` (by iterating to the beginning and swapping places).
14. Return `0` and stop algorithm.

Note 1: that step 3, 4 and 5 are never used with current affix files as type is always `0`.


## 3.2 Finding input pattern in replacement list

[`RepList::find`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx#L48)


### 3.2.1 Usage

Called from method [`RepList::add`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx#L78) and [`RepList::conv`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/replist.cxx#L124)


### 3.2.2 Preconditions

1. A `replist` has been constructed.
2. A string to search on `word` provided. Note that word is not necessarily a proper word but often a pattern.


### 3.2.3 Algorithm

1. Return position `ret` is initialized to `-1`.
2. Do a [binary search](https://en.wikipedia.org/wiki/Binary_search_algorithm) in the `replist` (starting in the middle with a preference for the right side where the longer matches may be) and store index of the longest match in `ret`.
3. Return `ret` and stop algorithm.



# 4 Affix manager

[AffixMgr](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3744)


## 4.1 Parsing conversion table

[`AffixMgr::parse_convtable`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3744)


### 4.1.1 Usage

Parsing conversion table is called in:
1. method [`parse_file`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L194) to:
    1. [parse input conversion table `ICONV`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L491), directly after parsing typical fault correcting table `REP` and directly before parsing output conversion table `OCONV`
    2. [parse output conversion table `OCONV`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L499), directly after parsing input conversion table `iCONV` and directly before parsing the phonetic translation table `PHONE`


## 4.1.2 Preconditions

1. An input parameter which is a string and is called `keyword` must contain either `ICONV` or `OCONV`.
2. The file manager, as in input parameter, must exist and while it is iterating through an affix file has encountered a line which starts exactly with the `keyword`.
3. An input parameter called `line`, which is a string, must contain line of the affix file where the file manager currently is at, while iterating.
4. A replacement list `replist` must exist as an I/O parameter and may contain a conversion table.


## 4.1.3 Algorithm

Parsing of affix has just encountered a line containing starting with 

Parsing conversion table is done in method [`parse_convtable`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/affixmgr.cxx#L3744):
1. If `replist` contains data then print error message on multiple table definitions with the line number of the affix file, return `false` and stop algorithm.
2. Search for string on the line after the keyword while ignoring any trailing whitespace and subsequent comment.
3. If no string is found or a string is found then print error message on missing data with the line number of the affix file, return `false` and stop algorithm
4. Convert the string found to an integer `numrl` which indicated the number of replacement list entries.
5. If the conversion was not successful then print error message on missing data (or incorrect entry number) with the line number of the affix file, return `false` and stop algorithm.
6. If `numrl` is less than 1 then print error message on incorrect entry number with the line number of the affix file, return `false` and stop algorithm.
7. Create a replacement list in `replist` which must be able to hold exactly `numrl` entries.
8. If creation fails then return `false` and stop algorithm.
9. Parse the next `numrl` lines of the affix file, ignoring any trailing whitespace or subsequent comment.
10. If there are no more lines to parse, return `false` and stop algorithm.
11. If a line does not start with `keyword` then print error message on table is corrupt with the line number of the affix file, return `false` and stop algorithm.
12. If a line does hold two patterns, separated by whitespace from the `keyword` and from each other (in other words, these two parameters are empty strings) then print error message on table is corrupt with the line number of the affix file, return `false` and stop algorithm.
13. Add the pattern pair to `replist` in the order as they are found in the affix file.
14. Return `true` and stop algorithm.

Note that any succeeding lines starting with the keywords are ignored. At the moment there is no error generated if more of these lines are in the affix file than the number indicated in the first line for such conversion table. This is probably the case for other types of tables too.



# 5 C string utilities

[`csutil`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/csutil.cxx)


## 5.1 Getting capitalization type

[`get_captype`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/csutil.cxx#L2443)


### 5.1.1 Usage

1. methods [`HunspellImpl::spell`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L356) and [`HunspellImpl::suggest`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L778) initial value of `NOCAP` is used but will be overwritten later by calling method `cleanword2`.
2. one but last step in method [`HunspellImpl::cleanword2`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L200), Hunspell must set the capitalization type to `NOCAP` for an empty string after cleaning the string where leading spaces are removed and trailing periods are removed.
3. the last step in method [`HunspellImpl::cleanword2`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L210), Hunspell sets capitalization type by calling method `get_cattype`.
4. method [`HunspellImpl::suggest`](https://github.com/hunspell/hunspell/blob/master/src/hunspell/hunspell.cxx#L859) when a suggestion is has capitalization type of `HUHCAP` and the suggestion contains a period `.`, Hunspell sets capitalization of the suggestion by calling method `get_cattype`.


### 5.1.2 Preconditions

Capitalization type of a string must have one value of:
1. `NOCAP` when string shall not have characters in upper case (propose to refactor to `CAP_NO`)
2. `INITCAP` when string shall have initial character in upper case and shall not have remaining characters in upper case (propose to refactor to `CAP_INIT`)
3. `ALLCAP` when string shall have all characters in upper case and string may have case-neutral characters (propose to refactor to `CAP_ALL`)
4. `HUHCAP` when string shall be in [lower camel case](https://en.wikipedia.org/wiki/Camel_case) (propose to refactor to `CAP_CAMEL`)
5. `HUHINITCAP` when string shall be in [upper camel case](https://en.wikipedia.org/wiki/Camel_case) (propose to refactor to `CAP_INITCAMEL`)


### 5.1.3 Algorithm

1. If the case conversion for the encoding of a string is unknown, the capitalization is `NOCAP` and stop algorithm.
2. Count the number of upper case characters in the string.
3. Count the number of case-neutral characters in the string.
4. Test is the first character of the string is upper case.
5. If the number of upper case characters in the string is equal to 0 the capitalization type is `NO_CAP` and stop algorithm.
6. Else, if the number of upper case characters in the string is 1 and the first character of the string is upper case, the capitalization type is `INITCAP` and stop algorithm.
7. Else, if the number of upper case characters in the string is equal to the number of characters in the string or the number of upper case characters in the string plus the number of case-neutral characters in the string is equal to the number of characters in the string, the capitalization type is `ALLCAP` and stop algorithm.
8. Else, if the number of upper case characters in the string is greater than 1 and the first character of the string is upper case, the capitalization type is `HUHINITCAP` and stop algorithm.
9. Else, the capitalization type is `HUHCAP` and stop algorithm.


### Remove ignored characters `remove_ignored_chars()`

Called beginning of `checkword()`

Iterate over string and remove all characters listed in affix file under IGNORED



# 6 Questions

1. Do we support environment variables such as seen in version 1, https://github.com/hunspell/hunspell/blob/master/src/tools/hunspell.cxx#L2006

2. Functionality for Mozilla is a macro, see https://github.com/hunspell/hunspell/blob/84955fecb0b3e3edcc4e736e5fd55e29495d4c4d/src/hunspell/hunspell.cxx#L454 should this be moved to an API parameter for methods with a certain default?

3. ~~Why have filenames different abbreviations for dictionary? Compare `dic_manager` and `dict_finder` in `hunspell2`.~~ Already answered these names are more conventional today.

4. Should we already start putting limits on input in order to keep the application and library safe. Examples are:
  * maximum number of characters in a word
  * maximum number of input files
  * maximum number of characters in command line arguments
  * maximum number of dictionaries that can be loaded
  * maximum numbers of paths to search for affix and dict. fills, suppose somebody created thousands of affix and dict. files
  * maximum numbers of affix that may be found, see example previous point

5. ~~Naming schemes of macros should start with most generic term, e.g. `IN_CMP_START` and `IN_CMP_END` are good, but `NOCAP` and `ALLCAP` are not. Proposal is to use `CAP_NO` and `CAP_ALL` here. This is practical for sorting/grouping, searching and auto completion.~~ Already using this in Nuspell.

6. Hard-coded detection of numerals, whitespace, hyphenation and punctuation should be done on more longer lists generated from Unicode standard. Definitions are in

    wget https://www.unicode.org/Public/zipped/latest/UCD.zip

 See at least the files:
* `PropList.txt`
* `PropertyAliases.txt`
* `PropertyValueAliases.txt`
* `UnicodeData.txt`

 And there is much more useful information for spell checking to be found. Will be easy to get latest file and generate custom internal look-up tables for Hunspell. Complete Unicode code charts in PDF are found in https://www.unicode.org/Public/UCD/latest/charts/

7. Command line tool `hunspell` must use macros from `config.h` for:
* `PACKAGE_STRING` in `print_version()` resulting in `hunspell 2.0.0` in first line output
* `PACKAGE_URL` in `print_help()` resulting in `https://hunspell.github.io` in last line output

8. Have the library also offer a method to query its version number. Implications are that there will be a dependency on `config.h`. If the library is able to report version number, then also command line tool `hunspell` should use that inside its method `print_version()`.

9. Offer verbose command line option `--verbose` that enables `clog << "`

10. Offer adding one additional dictionary (without affix file) in order to use English, German and Dutch medical dictionaries.

11. Remove code, bugs reports etc from Sourceforge and migrate/forward as much as possible to Github.

12. (re-examen first) Using local dict paths with and without .dic at the end results in different behavior. For both is reported that the dictionary is loaded, but only the -d command line argument without .dic at the end of the path works properly.

13. What should be the spelling of an empty string? Hunspell version 1 ignores it in words mode, but approves of it (finds the spelling correct) in lines mode. Version 2 (at the moment) marks it in word and line mode as incorrect.

14. (re-examen first) Question: How do I combine a top-level directory `make check-code-coverage` with `make check-TESTS` in directory `tests`?

15. (re-examen first) Proposal: Shall we use https://lvc.github.io/api-sanity-checker for testing of the API?

16. The macros for setting maximum time allowed to find suggestions should be set from the command-line or via the API. This would also apply to the number threats used. for finding suggestions. See also https://github.com/hunspell/hunspell/blob/master/src/hunspell/suggestmgr.hxx#L31

17. Sort the dictionaries found in version 2, see https://github.com/hunspell/hunspell/blob/master/src/hunspell2/finder.cxx#L602

18. For medical dictionaries, see also if https://en.wikipedia.org/wiki/Tall_Man_lettering needs a special classification of capitalization type.

19. Would it be good for performance to design generic storage and look-up classes with derived classes for:
    * RepList for ICONV and OCONV
    * AffixMgr for PFX and SFX
    * TODO for AF, AM, REP, MAP, PHONE, BREAK, COMPOUNDRULE, CHECKCOMPOUNDPATTERN.

 Options that are added a lot, could be added without directly sorting the storage. So the `add()` method would have to versions, `add_and_sort_directly()` and `add_and_mark_to_be_sorted()`. For the latter, any other usage would first trigger `sort()`. This would postpone sorting until the end of loading an affix file. 99.9% of all usage doesn't add more options after the affix file has been loaded.

20. Option `SET` in nuspell does not convert whatever the value is. Should this be converted to all upper case? Should it be case-sensitive?

21. ~~Should the documentation state that the order of the characters in the value of `TRY` is descending in (preferably or recommended) character frequency?~~ Yes, man page documentation has been updated with this.

22. ~~A dot `.` in a braced set in an prefix or suffix option `[.]` is **not** considered to match with _any character_ according to the source code, but is outside of braces, see also https://github.com/hunspell/hunspell/blob/master/src/hunspell/affentry.cxx#L162 Should this also be mentioned in the man page documentation? (Note that a dash `-` never has a special regex meaning here. This part is however documented.)~~ Fixed

23. What should the command-line application do if both -G and -l are provided as parameters? Independent whether also -L has been provided.

24. In the `docs` directory man page level 4 is mentioned, but it is non-exsiting. Remove those references or change them to another level?

25. In the `docs` directory is a directory `hu`. Why is called like that and what does it do?

26. Currently in gedit with Hunspell en_US and nl_NL, the word ¹ is spelled incorrectly. A bit off-topic, but this needs to be supported with our implementation regarding words which are numbers. See `NNUM` in `HunspellImpl::spell()`.


# 7 Glossary

An **affix** is defined in https://en.wikipedia.org/wiki/Affix

A **prefix** is defined in https://en.wikipedia.org/wiki/Prefix

A **suffix** is defined in https://en.wikipedia.org/wiki/Suffix

an **infix** is defined in https://en.wikipedia.org/wiki/Infix

A **dictionary file** is a file containing dictionary of with words. Each word can have optional affix flags to support conjugation. Abbreviation is **dic** or **dict**

An **affix file** is a file containing rules on how to extend or limit spell checking and generation of suggestions based on the words of a dictionary file. Abbreviation is **aff**

A **token** is a word that is being checked for spelling or word for which suggestions are being looked up for

A **stem** is defined in https://en.wikipedia.org/wiki/Word_stem

A **word** is defined in https://en.wikipedia.org/wiki/Words

A **compound** is defined in https://en.wikipedia.org/wiki/Compound_(linguistics)

A **morpheme** is defined in https://en.wikipedia.org/wiki/Morpheme

A **root** is defined in https://en.wikipedia.org/wiki/Root_(linguistics)

A **compound** is a word which is constructed from two or more other words, sometimes with small spelling changes. Abbreviation is **cpd**

A **condition** is a TODO. Abbreviation is **cond**

A **length** is usually the length of a word or sometimes the length of a part of a word. Abbreviation is **len**


# 8 Macros


## 8.1 Header files

Each header file defines a macro, for example `#HUNSPELL_DIC_MANAGER_HXX` is defined in `dic_manager.hxx`. Some legacy can also be found in e.g. `#MYSPELLMGR_H_` in `hunspell.h` and `MYSPELLMGR_HXX_` in `hunspell.cxx`. These macros for version 1 have all an underscore at the end.


## 8.2 Compilation macros

Marcos used for compilation are:
* version information (from `AC_INIT` in `configure.ac` via `Makefile`) which can be used in macro definitions:
  * `HUNSPELL_VERSION_MAJOR = 1`
  * `HUNSPELL_VERSION_MINOR = 6`
  * `PACKAGE_VERSION = 1.6.2`
  * `VERSION = 1.6.2`
* platform and compiler:
  * `#_POSIX_VERSION` for [GNU/Linux distributions and macOS](https://en.wikipedia.org/wiki/POSIX)
  * `#_WIN32`for [Windows](https://en.wikipedia.org/wiki/Windows_API)
  * `#__MINGW__` for [Minimalist GNU for Windows](https://en.wikipedia.org/wiki/MinGW)
  * `#__APPLE__` TODO
  * `#__MACH__` TODO
  * `#__unix` TODO
  * `#_MSC_VER` for header inclusion, built-ins or defining numeric limits on Windows
  * `#__GNUC__` opposite of `_MSC_VER` on [GNU Compiler Collection](https://en.wikipedia.org/wiki/GNU_Compiler_Collection)
  * refactored:
    * ~~`#WIN32`~~
    * ~~`#W32`~~
    * ~~`#GCC`~~
    * ~~`#__cplusplus`~~
* client (so far only version 1):
  * `#MOZILLA_CLIENT` alternate header inclusion and alternate code behavior!
  * `#OPENOFFICEORG` header inclusion and alternate code behavior!
* library (so far only version 1):
  * `#HAVE_CURSES_H` TODO
  * `#HAVE_ICONV` TODO
  * `#HAVE_LANGINFO_CODESET` TODO
  * `#HAVE_LIBINTL_H` TODO
  * `#HAVE_LOCALE_H` TODO
  * `#HAVE_NCURSESW_H` TODO
  * `#HAVE_READLINE` TODO

## 8.3 Miscellaneous macros

The following macros might be refactored, mainly because the related functionality is out of scope for version 2.0 or is reimplemented in a way requiring less macros:
* logging:
  * ~~`#LOG`~~
  * ~~`#DEBUG`~~ TODO Perhaps reintroduce for loging?
  * ~~`#LOGFILE`~~ Windows only
* finder:
  * ~~`#LIBDIR`~~
  * ~~`#USEROOODIR`~~
  * ~~`#OOODIR`~~
  * ~~`#HOME`~~
  * ~~`#DICBASENAME`~~
  * ~~`#DIRSEPCH`~~
  * ~~`#DIRSEP`~~
  * ~~`#PATHSEP`~~
* compression:
  * ~~`#CODELEN`~~
  * ~~`#BASEBITREC`~~
  * ~~`#BUFSIZE`~~
  * ~~`#DESC`~~
  * ~~`#EXTENSION`~~
  * ~~`#ESCAPE`~~
  * ~~`#HZIP_EXTENSION`~~
  * ~~`#MAGIC`~~
  * ~~`#MAGIC_ENCRYPT`~~
  * ~~`#MAGIC_ENCRYPTED`~~
  * ~~`#MAGICLEN`~~
  * ~~`#MSG_OPEN`~~
  * ~~`#MSG_FORMAT`~~
  * ~~`#MSG_MEMORY`~~
  * ~~`#MSG_KEY`~~
  * ~~`#UNCOMPRESSED`~~
* parser:
  * ~~`#__PATTERN_LEN2__`~~
  * ~~`#__PATTERN_LEN__`~~
  * ~~`#ENTITY_APOS`~~
  * ~~`#UTF8_APOS`~~
  * ~~`#APOSTROPHE`~~
  * ~~`LATIN1`~~
  * ~~`LATIN1_LEN`~~
  * ~~``~~
  * ~~``~~
  * ~~``~~
  * ~~`#MAXLNLEN 8192`~~ Do we have to watch for this too?
* n/a:
 * ~~`#__USE_MISC`~~
 * ~~`#ENABLE_NLS`~~
 * ~~`#HUNSTEM`~~
 * ~~`#MAXCOMPOUND`~~


* TODO:
  * `#HUNSPELL_WARNING` TODO
  * `#HUNSPELL_WARNING_ON` TODO
  * `#HUNSPELL_STATIC` TODO
  * `#MAXLNLEN` TODO
  * `#MAXWORDLEN` TODO
  * `#SZOSZABLYA_POSSIBLE_ROOTS` TODO
  * `#XPRODUCT` munch/unmunch
  * `#UTF_LST_LEN` TODO


## 8.4 Global constants

Several macros are used representing mostly integer values for global constant values. See for example https://github.com/hunspell/hunspell/blob/d608646a1099ddabbba0457a77b8135bd4c7a659/src/hunspell/atypes.hxx#L63 with some according to a naming scheme:
* `#ae[A-Z8]+` for affix entry options
* `#IN_CPD_NOT` for compound options, not a compound
* `#IN_CPD_BEGIN` for compound options, begin of compound
* `#IN_CPD_END` for compound options, end of compound
* `#IN_CPD_OTHER` for compound options, other compound
* `#SPELL_[A-Z]+` for info options

And in https://github.com/hunspell/hunspell/blob/d608646a1099ddabbba0457a77b8135bd4c7a659/src/hunspell/csutil.hxx#L89 for example with a naming scheme:
* casing:
  * `#NOCAP` no capitalization
  * `#INITCAP` initial capitalized (TODO note the initial capitalization of IJ in Dutch words such as IJsselmeer)
  * `#ALLCAP` all caps
  * `#HUHCAP` TODO?
  * `#HUHINITCAP` TODO?
* `#SPELL_[A-Z]+` for encoding and keystring
* `#MORPH_[A-Z_]+` for morphological fields
* `#MSEP_[A-Z]+` for morphological fields
* `#DEFAULTFLAGS 65510`
* `#FORBIDDENWORD 65510`
* `#ONLYUPCASEFLAG 65511`

Some other, more solitary defined, macros also play an important role. Some are:
* `#SETSIZE 256`
* `#CONTSIZE 65536`
* `#MINCPDLEN`
* `#MAXCOMDLEN`
* `#MAXCONDLEN_1`
* `#MAXACC`
* `#FLAG unsigned short`
* `#FLAG_NULL 0x00`
* `#FREE_FLAG(a)`
* `#dupSFX` check suffix flag duplication
* `#dupPFX` check prefix flag duplication
* `#DEFAULTDICNAME "default"`
* `#VERSION`
* `#HUNSPELL_VERSION`
* `#INPUTLEN 50` maximum line length for curses
* `#HUNSPELL_PIPE_HEADING`
* `#HUNSPELL_HEADING`
* `#ODF_EXT`
* `#DMAX` maximum of doctionaries to load in hunspell tool
* `#H_DEPRECATED` for deprecating method definitions
* `#ROTATE_LEN 5`
* `#ROTATE(v, q)`
* `#H_OPT`
* `#H_OPT_ALIASM`
* `#H_OPT_PHON`
* `#HENTRY_WORD(h)`
* `#USEWORD 1000` approximate of user defined words
* `#HASHSIZE 256`
* `#MAXPHONETLEN 256`
* `#MAXPHONETUTF8LEN (MAXPHONETLEN * 4)`
* `#HENTRY_WORD(h)`
* `#LIBHUNSPELL_DLL_EXPORTED`
* `#BUILDING_LIBHUNSPELL`



munch:
* `#MAX_LN_LEN 200`
* `#MAX_WD_LEN 200`
* `#MAX_PREFIXES 2048`
* `#MAX_SUFFIXES 2048`
* `#MAX_ROOTS 20`
* `#MAX_WORDS 5000` 100 times smaller than in unmunch
* `#ROTATE_LEN 5`
* `#ROTATE(v, q)`
* `#SET_SIZE 256`
* `#XPRODUCT`
unmunch:
* `#MAX_LN_LEN 200`
* `#MAX_WD_LEN 200`
* `#MAX_PREFIXES 256`
* `#MAX_SUFFIXES 256`
* `#MAX_WORDS 500000` 100 times larger than in munch
* `#ROTATE_LEN 5`
* `#ROTATE(v, q)`
* `#SET_SIZE 256`
* `#XPRODUCT`
suggestion:
* `#MAX_ROOTS 100`
* `#MAX_WORDS 100`
* `#MAX_GUESS 200`
* `#MAXNGRAMSUGS 4`
* `#MAXPHONSUGS 2`
* `#MAXCOMPOUNDSUGS 3`
* `#TIMELIMIT (CLOCKS_PER_SEC >> 2)` timelimit: max ~1/4 sec (process time on Linux) for a time consuming function
* `#MINTIMER 100`
* `#MAXPLUSTIMER 100`
* `#NGRAM_LONGER_WORSE`
* `#NGRAM_ANY_MISMATCH`
* `#NGRAM_LOWERING`
* `#NGRAM_WEIGHTED`







report on missing condition in affix files

implement simple cache in normal_loop

Hard to edit is file ~/.config/QtProject/QtCreator.ini regarding ProjectExplorer.CustomExecutableRunConfiguration.Arguments for run definitions.

Feature request QtCreator, run definitions sorting is case sensitive when defining but is case sensitive under the button on the lower left of the screen

Report bug Doxugen on call graphs for templates, see Condition


contact
https://www.openbsd.org/report.html
https://netbsd.org/support/

optimize
aff_data.cxx:		auto r = regex(R"(\((..)\)([?*]?))");
aff_data.cxx:		auto r = regex(R"(\(([0-9]+)\)([?*]?))");

Look at all closed Nuspell issues


when zipping, remove whitespace and comments

remove boost chrono if not needed anymore

translation of strings for logging via https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/namespaceboost_1_1locale_1_1gnu__gettext.html

do we need to use https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/namespaceboost_1_1locale_1_1util.html#ad9737569d0e2d6b08885b01aba308365 in main or other places?

for sorting words according to locale, use https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/collate_8cpp-example.html


## Boost Locale and ICU for parsing

To mimic https://uniseg-python.readthedocs.io/en/latest/index.html see also https://bitbucket.org/emptypage/uniseg-python/src/e4077d17d026/uniseg/?at=default use:
* https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/namespaceboost_1_1locale_1_1utf.html
* https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/boundary_8cpp-example.html
* https://www.boost.org/doc/libs/1_68_0/libs/locale/doc/html/namespaceboost_1_1locale_1_1boundary.html
* http://site.icu-project.org/

matrix with compilers and version supported

API/ABI Hunspell and Aspell

Adaptatin by Enchant

performance also against aspell

functionality also against microsoft

Google Summer of Code

aff_data warnings and errors refer to line number, but not to filename, this is confusing as warnings and errors from aff and dic file are reported mixed through each other.

Check if max word length (shrink and condition for test), max recursion, etc can be lowered by using test data

Add @throws when 2.0 is final

Automatically sort TRY, REP etc. by char frequency from dict file for faster and improved suggestions.