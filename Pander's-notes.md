This pages contain personal notes from Pander, one of the developers. They range from details command for setting op a development environment to ongoing analysis. This page is a constant work in progress and might help beginners gettings started with Nuspell development.

# 1 Setting up IDE with git integration

Below is a more detailed description for opening the project and setting up git at the same time.

## 1.1 Installation

Install and configuring Qt Creator as described in [[IDE Setup]]. Do not install via `apt-get` as it often lags behind a lot. Install on Ubuntu also the packages `git g++ cmake libboost-locale-dev libicu-dev ronn`. To be sure that no old Qt Creator configuration files concerning Nuspell are on your systems, see the result of `find ~/.???* -name '[Qq]t*'`

## 1.2 Importing

Make sure that `/home/YOURUSERNAME/workspace/nuspell` or whatever path is relevant is not yet existing. Start QtCreator and choose `File / New File or Project...` or `Ctrl+N` and choose under `Import Project` the option `Git Clone`. For `Repository` fill out `https://github.com/nuspell/nuspell.git` and change `Path` to `/home/YOURUSERNAME/workspace`. This will clone the repository and set up the integration of it with QtCreator.

## 1.3 Unit tests

Test if all works by build the project with `Ctrl+B`. In bottom left of the screen under the icon `nuspell Debug`, choose `unit_test` and run the test with `Ctrl+R` or clicking on the green play icon.

## 1.4 Debug test

Click on the left side of the screen on the icon `Projects` and choose `Run`. For the `Run configuration` choose `nuspell-bin`. Add to `Command line arguments` the value `~/workspace/nuspell/AUTHORS`.

Clink on the left side on the icon `Edit` and open in the project tree the file `nuspell / src / nuspell / nuspell / dictionary.cxx`. Find the method `auto Dictionary::spell(` and set a break point on the first `if` by clicking once on the line number.

Start the debugger by clicking on the green icon with the bug on in on the left side of the screen. The debugger will start and pause on the break point. Hover the mouse over the input parameter `word` en the header of the method to see what the value is or see the contents of the variables in the watch pane on the right side of the screen. With `F5` the debugger can be continued.

Alternatively, run `~/workspace/build-nuspell-Desktop-Debug/src/nuspell/nuspell ~/workspace/nuspell/AUTHORS` from the command line.

## 1.5 Development

Before starting to change code, choose `Tools / Git / Local Repository / Branches...` and on the right side of the screen all the branches will be visible. Right click on `Local Branches` and choose `Add..` in order to add a new branch to develop in.

## 1.6 Settings

Under `File / Sessions / Manage...` check the option `Restore last session on startup` and choose `Close`.

**THIS IS WORK IN PROGRESS**

# 2 Virtual machines

Virtual machines can be used for development of Nuspell and Nuspell packages on other operating systems then you have available.

Install the package `virtualbox-qt`. Configuration files are found in `~/.VirtualBox` in case some cleaning up is needed.

Download a a virtual machine image from https://www.osboxes.org/virtualbox-images/ and extract with `7za x filename.7z`. Move the extracted VDI file to `~/VirtualBox VMs`. Then, run `virtualbox` and add the `.vdi` image via `Ctrl+N`.

Choose 4096 MG RAM or less if it is in the orange or red. Then select `Use an existing virtual hard disk file` and choose the VDI file. After it has been created, click settings to see if there are any issues to solve. Set under `General / Advanced` the value of Shared Clipbaord to Bidirectional. Set under `System / Processor` CPU to a value of 2, or 4 if it does not go outside the green.

Start the VM. Under `File / Preferences...` set under Display the Maximum Guest Screen Size to Hint and set a Width of 800 and Height of 600. Note that the default username is `osboxes` and the password is `osboxes.org`. If all works, remember to remove the downloaded 7z file and not the directory `~/Downloads/64bit`.


# 3 Git usage

Show git branches

    git branch

Rebase last three commits before pushing

    git rebase -i HEAD~3

Rebase last three commits after pushing

    git rebase -i origin/master~3 master
    git push origin +master

Rest to HEAD (or specific commit SHA)

    git reset --hard HEAD

# 5 Release guide

For each release, please consider:
1. update changelog
2. update source package files
3. release with label on GitHub
4. announce release on:
    1. [own website](https://nuspell.github.io)
    2. [Twitter](https://twitter/com/nuspell1)
    3. [Facebook](https://facebook/nuspell)
    4. [Fosstodon](https://fosstodon.org/@nuspell)
    5. Reddit (not enough karma yet)
    6. [Phoronix](https://phoronix.com/forums/forum/software/programming-compilers)
    7. [Fresh FOSS](https://freshfoss.com) (no idea yet how to add)
    8. [DistroWatch](https://distrowatch.com) (have to request inclusion of package before June)

# 6 Points of care

Some personal notes. The affix file can hold a wide range of settings. For some of these settings, some point need extra attention. Most of this data is also found in the file format documentation. Here these points are summarized to quickly check if nothnig has been forgotten.

Option | Remarks
---|---
`SET` | Use `UTF-8` in stead of `UTF8`, which is supported, see `iconv -l`. The default value is `ISO8859-1`. This only refers to the character encoding in the affix file and dictionary file, not to any input or output file for spell checking.
`LANG` | In Hunspell, this triggered also language specific code. Nuspell uses it to set the locale. Since Nuspell's functionality is based on libraries that use the locale settings, Nuspell doesn't need its own language specific code. For I/O, a locale is generated according to the `-i` argument and the value of `LANG`. For affix and dictionary, a locale is generated  according to `SET` and `LANG`. The functioning of the locale depends on `LANG` and not the encoding. The default value is `en_US`.
`TRY` | It is not possible to include a space character. Sorting the characters from high to low character frequency might speedup finding of suggestions. Default is an empty string.
`WORDCHARS` | This is relevant for Hunspell for parsing. do not include a space here. This has been deprecated in Nuspell where nothing is done with this value. It is only read and stored. Default is an empty string.
`BREAK` | Default break patters are `-`, `^-` and `-$`. The order is important. Here `^` and `$` represent begin and end of word. An underscore `_` can be used to indicate a space. Internally, after parsing the dictionary, a space is stored. This is important for unit testing. Note that `--` represents an n-dash.
`PFX`, `SFX` | A value of `0` in the second field indicates that there are no stripping characters. Internally, this is stored as an empty string. This is important for unit testing. A value of `.` in the fourth field indicates that there is no condition, i.e. it matches any character. Normally this is a limited regex supporting characters, wildcard `.`, square braces `[` and `]` (for any of and for none of via `^`). The dash or hyphen `-` has no special meaning here.



The dictionary file has the following points of attention.

Option | Remarks
---|---
slash `/` | A slash indicated that what follows are flags. In order to use a slash in a word, escape it with a backslash first, such as `\/`

*THIS IS WORK IN PROGRESS, the order is temporarily and the content needs another overhaul and to be extended a lot*

# 4 TODOs

3. investigate wordchars is used after all
5. omit special casting letters, note dotted i for crh is not supported by boost
6. note where to use using boost::locale::fold_case https://www.w3.org/International/wiki/Case_folding
7. add to doc https://github.com/boostorg/locale/blob/develop/examples/conversions.cpp
10. not passing locale https://github.com/boostorg/locale/blob/develop/test/test_convert.cpp https://github.com/boostorg/locale/blob/develop/test/test_generator.cpp
11. bug dotted i https://github.com/boostorg/locale/blob/develop/test/test_std_convert.cpp
12. check all boost::trim_right_if etc for use locale
13. https://theboostcpplibraries.com/boost.stringalgorithms split
14. boost regex https://theboostcpplibraries.com/boost.stringalgorithms
15. feature request boost TEST_CASE("boost locale has icu", "[locale_utils]")

// works only if a locale has been generated on the operating system
// list all locales `$ locale -a` and interpret UTF-8 for utf8
// generate a locale with `$ sudo locale-gen "de_DE.UTF-8"`
// update system for new locales `$ sudo dpkg-reconfigure locales`



# 7 Questions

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

12. (re-examen first) Using local dict paths with and without .dic at the end results in different behavior. For both is reported that the dictionary is loaded, but only the -d command line argument without .dic at the end of the path works properly.

13. What should be the spelling of an empty string? Hunspell version 1 ignores it in words mode, but approves of it (finds the spelling correct) in lines mode. Version 2 (at the moment) marks it in word and line mode as incorrect.

16. The macros for setting maximum time allowed to find suggestions should be set from the command-line or via the API. This would also apply to the number threats used. for finding suggestions. See also https://github.com/hunspell/hunspell/blob/master/src/hunspell/suggestmgr.hxx#L31

18. For medical dictionaries, see also if https://en.wikipedia.org/wiki/Tall_Man_lettering needs a special classification of capitalization type.

19. Would it be good for performance to design generic storage and look-up classes with derived classes for:
    * RepList for ICONV and OCONV
    * AffixMgr for PFX and SFX
    * TODO for AF, AM, REP, MAP, PHONE, BREAK, COMPOUNDRULE, CHECKCOMPOUNDPATTERN.

 Options that are added a lot, could be added without directly sorting the storage. So the `add()` method would have to versions, `add_and_sort_directly()` and `add_and_mark_to_be_sorted()`. For the latter, any other usage would first trigger `sort()`. This would postpone sorting until the end of loading an affix file. 99.9% of all usage doesn't add more options after the affix file has been loaded.

20. Option `SET` in nuspell does not convert whatever the value is. Should this be converted to all upper case? Should it be case-sensitive?

21. ~~Should the documentation state that the order of the characters in the value of `TRY` is descending in (preferably or recommended) character frequency?~~ Yes, man page documentation has been updated with this.

22. ~~A dot `.` in a braced set in an prefix or suffix option `[.]` is **not** considered to match with _any character_ according to the source code, but is outside of braces, see also https://github.com/hunspell/hunspell/blob/master/src/hunspell/affentry.cxx#L162 Should this also be mentioned in the man page documentation? (Note that a dash `-` never has a special regex meaning here. This part is however documented.)~~ Fixed

24. In the `docs` directory man page level 4 is mentioned, but it is non-exsiting. Remove those references or change them to another level?

26. Currently in gedit with Hunspell en_US and nl_NL, the word ¹ is spelled incorrectly. A bit off-topic, but this needs to be supported with our implementation regarding words which are numbers. See `NNUM` in `HunspellImpl::spell()`.


# 8 Glossary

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


# 9 Macros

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

Purge TRY string from recurring characters to improve speed of suggestions

Potential funding organisations are:
* [Adobe](https://www.adobe.com/about-adobe/sponsorship.html) (and in [Dutch](https://www.adobe.com/about-adobe/sponsorship.html)) and [Matching Grants](https://www.adobe.com/corporate-responsibility/community/matching-grants.html)
* [Mozilla](https://wiki.mozilla.org/MOSS)
* [Apple](https://developer.apple.com/)
* [Google](https://opensource.google.com/docs/growing/funding/)
* [Opera](https://www.operasoftware.com/press/contact)
* [The Document Foundation](https://www.documentfoundation.org/contacts/get-in-touch/) for LibreOffice
* [Canonical](https://community.ubuntu.com/t/ubuntu-donations-funding/29) for Ubuntu

* language bindings: TODO move to Wikipedia
    * [AndroidHunspellService](https://github.com/mweimerskirch/AndroidHunspellService) (for Android, based on the Chromium fork of Hunspell)
    * [Enchant](http://www.abisource.com/enchant/) (Generic spelling library from the Abiword project)
    * [XSpell](http://sourceforge.net/projects/openxspell/) (macOS port, but Hunspell is part of the macOS from version 10.6 (Snow Leopard), and now it is enough to place the Hunspell dictionary files into ~/Library/Spelling or /Library/Spelling for spell checking)
    * [Delphi](http://downloads.sourceforge.net/hunspell/delphi.zip)
    * Java ([JNA](http://dion.swamp.dk/hunspell.html), [JNI](http://tkltrans.sourceforge.net/magyar/huncheck.tar.gz) and [Lucene](https://www.programcreek.com/java-api-examples/index.php?api=org.apache.lucene.analysis.hunspell.Dictionary))
    * [Perl](http://search.cpan.org/~eleonora/text_hunspell_1.2/Hunspell.pm)
    * [.NET](http://nhunspell.sourceforge.net/)
    * [.NET Standard](https://github.com/aarondandy/WeCantSpell.Hunspell)
    * [Python](https://pypi.python.org/pypi/org.keyphrene)
    * Ruby ([1](http://rubyforge.org/projects/ruby-hunspell/), [2](http://rubyforge.org/projects/hunspell), [3](http://rubygems.org/gems/hunspell-ffi))
    * [UNO](http://downloads.sourceforge.net/hunspell/hunspell_UNO_1.2.tar.gz)
    * [RichEdit](http://sourceforge.net/projects/hunspell/files/Misc/RichEdit/).

Try improved restoring capitalization with PHONE



# Possible usage

* https://github.com/tsujan/FeatherPad
* https://github.com/tsujan/FeatherNotes
* https://www.scribus.net
* https://launchpad.net/onboard
* http://www.aegisub.org
* https://calibre-ebook.com
* https://www.codelite.org
* http://codeblocks.org
* http://dv4l.berlios.de
* https://github.com/bernhardu/dvbcut-deb
* http://dvbackup.sourceforge.net

hunspell: chromium-browser, dvbcut, dvblast, dvbsnoop, dvbstream, dvbstreamer, dvbtune, dvcs-autosync, dvd+rw-tools, dvd-slideshow, dvdauthor, dvdbackup, dwz, e2fsprogs, ebtables, ec2-hibinit-agent, ed, edk2, efibootmgr, efivar, eject, elfutils, emacs, emacsen-common, enchant, enchant-2, entrypoints, eo-spell, eoconv, eog, eog-plugins, espa-nol, espctag, espeak, espeak-ng, espeakedit, espeakup, esperanza, espresso, esptool, featherpad, focuswriter, ghostwriter, goldendict, gwaei, hspell, hunspell-bo, hunspell-dz, ifrench, ifrench-gut, ifrit, ifscheme, ifstat, iftop, ifupdown, ifupdown-extra, ifupdown-multi, ifupdown2, ifuse, igaelic, igal2, igdiscover, igerman98, igmpproxy, ignition-cmake, ignition-cmake2, ignition-common, ignition-fuel-tools, ignition-math2, ignition-math4, ignition-msgs, ignition-transport, ignore-me, igor, igraph, igtf-policy-bundle, ii, ii-esu, iio-sensor-proxy, iirish, ispell-czech, ispell-fi, ispell-fo, ispell-gl, ispell-lt, ispell-tl, ispell-uk, ispell.pt, ispellcat, isrcsubmit, isso, istack-commons, istgt, isync, italc, itamae, iucode-tool, iw, jackd2, libgtk2-spell-perl, libreoffice, libtext-hunspell-perl, link-grammar, lokalize, mudlet, mythes, nixnote2, norwegian, onboard, pkg-perl-tools, pkg-php-tools, pkgconf, pkgdiff, pkgsel, pkgsync, pktanon, pktools, pktstat, plume-creator, psi-plus, qtvirtualkeyboard-opensource-src, sigil, sonnet, sphinxcontrib-spelling, tea, texstudio, texworks, thunderbird
