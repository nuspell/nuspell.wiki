This page documents development of Nuspell integration in Firefox


# 1 Prerequisites

Alls is done on Ubuntu 20.04 LTS. Installed the prerequisites as is documented
in the file README.md and
[[Enchant integration|Enchant-integration#1-build-and-install-nuspell]].


# 2 Downloading Firefox source files

Several methods exist, but here the source files from Github are used. Create a
fork of the repo on https://github.com/mozilla/gecko-dev and clone it with:

    git clone https://github.com/nuspell/gecko-dev.git

Subsequently, get upstream with:

    cd gecko-dev
    git remote add upstream https://github.com/mozilla/gecko-dev.git
    git fetch upstream

So that when needed, rebase with upstream is possible with:

    git rebase -i upstream/master
    git push -f origin

Best is to stick to a specific working upstream commit during development.

The branches where the result can be found are called:
- nuspell as main branch
- nuspell-dev as development branch
- nuspell-icu a branch using ICU file encoding converter instead of Rust libraries.

The legacy development branch is called `nuspell-old`. Development branch are
are created with e.g.:

    git checkout nuspell
    git checkout -b nuspell-dev nuspell
    git push --set-upstream origin nuspell-dev


# 3 Installing build tools

It is very **important** to (re)read the
[Mozilla Developers guide](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build/Linux_and_MacOS_build_preparation)
as how to build Firefox as it can change.

Install clang:

    apt-get install clang

Note: building with clang version 9 can result in a segmentation fault on some
hardware and is best avoided. Version 10 is preferred, version 8 also works.

Add at the bottom of `~/.profile` the lines:

    export PATH="$HOME/.cargo/bin:$PATH"
    export PATH="$HOME/.mozbuild/git-cinnabar:$PATH"
    export PATH="$HOME/.local/bin:$PATH"

Then, run:

    . ~/.profile

and check if the path has been extended with:

    echo $PATH

Remove previously installed build tools:

    rm -rf ~/.cargo ~/.rustup ~/.mozbuild ~/.cache/pip

Support `pop` as a valid Debian distro by running:

    cd python/mozboot/mozboot/
    if [ $(grep -c "    'pop'," bootstrap.py) -eq 0 ]; then
        sed -i -e "s/    'neon',/    'neon',\n    'pop',/" bootstrap.py
    fi
    cd ../../..

Start the bootstrap process with:

    ./mach bootstrap

and choose `2` for building Firefox without artifacts.

When prompted for your password to install packages, please do so. Also
respond to additional questions. Do not install build system telemetry
and do not install Mercurial (choose `3`) when you are working with Git.

It is possible that you have to rerun `./mach bootstrap`, do that as
many times as you need to and take note about instructions that are given.

Even if the path has been properly extended, open another shell or terminal
and run:

    ./mach install-moz-phab

Now you can run:

   ./mach configure

Then build with:

    ./mach build

and run the application with:

    ./mach run

See also the text below called how to amend the ICU configuration.


# 4 Documentation

Documentation can be generated with:

    sudo apt-get install npm
    sudo npm install -g jsdoc@3.5.5
    ./mach doc

This will start a local web service on port 5500 and open a web browser to it.
Make sure to stop the web service with `Ctrl+C` when done using the
documentation. This documentation is not related to using the spelling checker.

See also online documentation:
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Guide/Internal_strings
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Glue_classes

Doxygen can also be used to generate API documentation of the source files, but
it is not supported in the repo.


# 5 Testing

See also
https://developer.mozilla.org/en-US/docs/Mozilla/QA/Running_automated_tests

## 5.1 Manual user tests

Manual user test can be run with mainly:

    ./mach run extensions/spellcheck/tests/mochitest/test_bug1170484.html

and additionally:

    ./mach run extensions/spellcheck/tests/mochitest/test_bug1272623.html

where the checking is initialed on a page load. When the text area to check is
clicked once, the check will be done again and if needed the red squiggly lines
will appear under the incorrectly spelled word. With right click on an
incorrectly spelled word, the suggestions can be viewed.

## 5.2 Manual Non-ASCII user tests

Dictionaries as add-ons for Firefox can be found at
https://addons.mozilla.org/en-US/firefox/language-tools/
Links below can be installed manually by clicking the `Add to Firefox` button.

For testing UTF-8 encoding with non-ASCII characters, install Belarusian
dictionary
https://addons.mozilla.org/en-US/firefox/addon/belarusian-spellcheck-webext/
and test `белаурская` which should be incorrect and suggest `беларуская`.

For testing ISO8859-1 encoding, install Aragonese dictionary
https://addons.mozilla.org/en-US/firefox/addon/corrector-ortografico-aragones/
and test `araognés` which should be incorrect and suggest `aragonés`.

For testing ISO8859-2 encoding, install Czech dictionary
https://addons.mozilla.org/en-US/firefox/addon/czech-spell-checking-dictionar/
and test `češitna` which should be incorrect and suggest `čeština`.

For testing ISO8859-15 encoding, install Italian dictionary
https://addons.mozilla.org/en-US/firefox/addon/dizionario-italiano/
and test `itailano` which should be incorrect and suggest `italiano`.

For testing KOI8-R encoding, install Russian dictionary from
Install manually Russian dictionary Firefox add-on for KOI8-R testing from
https://addons.mozilla.org/en-US/firefox/addon/russian-spellchecking-dic-3703/
and test `русксие` which should be incorrect and suggest `русские`.

## 5.3 Manual user test system dictionary

The following lines need to be in `~/.mozbuild/machrc` in order to enable
searching and loading for system dictionaries:

    [runprefs]
    spellchecker.dictionary_path=/usr/share/hunspell

For testing system dictionary with UTF-8 encoding, install Dutch dictionary:

    sudo apt-get install hunspell-nl

Test `Nedelrands` which should be incorrect and suggest `Nederlands`.

For testing system dictionary with ISO8859-7 encoding, install Greek dictionary:

    sudo apt-get install hunspell-el

Test `Εληλνικά` which should be incorrect and suggest `Ελληνικά`.

## 5.4 Unit tests

Unit tests can be run with:

    ./mach test extensions/spellcheck/nuspell/tests/unit/test_nuspell.js
    ./mach test extensions/spellcheck/nuspell/tests/unit/test_nuspell_unicode_paths.js

Here `test` can also be `xpcshell-test`.

Note that these scripts for the Hunspell implementation had a bug and did not
read the last line of the test data input files (`.good` and `.wrong`). This has
been fixed in by this project. Additionally, in order to complete the testing,
testing of suggestions has also been implemented in this test script.

## 5.5 Integration tests

Integration tests can be run with:

    ./mach test extensions/spellcheck/tests/mochitest/test_bug1170484.html
    ./mach test extensions/spellcheck/tests/mochitest/test_bug1272623.html

use `Ctrl+Q` to quit a test. Here `test` can also be `mochitest`

## 5.6 Browser chrome tests

Browser chrome tests can be run with:

    ./mach test extensions/spellcheck/tests/chrome/test_add_remove_dictionaries.xhtml

Here `test` can also be `mochitest-browser` or `mochitest -f browser`.

All tests can be run with:

    ./mach test extensions/spellcheck/

## 5.7 Print lines

To enable debug messages to the command line, uncomment in
`src/mozInlineSpellChecker.cpp` the line:

    //#define DEBUG_INLINESPELL

and in `src/mozInlineSpellWordUtil.h` uncomment the line:

    //#define DEBUG_SPELLCHECK

but are not that relevant for the integration.

Temporary debug messages can also be added to source files and start with:

      printf("DEBUG

## 5.8 Debugger

See https://firefox-source-docs.mozilla.org/contributing/editor.html and
https://developer.mozilla.org/en-US/docs/Developer_Guide/Editor_Configuration
for debugging the application in an IDE. For Qt Creator, activate the plugin
called `CompilationDatabaseProjectManager (experimental)`.

Use the following command (until configuration changes) to create a compilation
database:

    ./mach build-backend -b CompileDB

This will generate `./obj-x86_64-pc-linux-gnu/compile_commands.json` which can
is to be used in Qt Creator.


# 6 Development

The approach has been to refactor the existing spellchecker to use Nuspell. This
is described here. Where needed, references to git branches and commits are made.
The build, run and test commands discussed above have been used. The types of
changes have been separated into different git commits. such as as code, tests,
comments, etc.

The files are located in `extensions/spellcheck/` and are divided over five
directories. The interface is defined in `idl/`. Note that the implementing
methods' name all start with an uppercase character. In `locales/` is the
default `en_US` dictionary. Top-level tests for the extension are found in
`tests/` and the implementation is in the `src/` and `nuspell/` directories.

In the latter two, an update script for Nuspell has been added, work has been
done in the integration called `glue` and functionality that was not needed
anymore has been removed. Several changes and improvements have been made which
will be discussed below.

To create an installer tarbal, run:

    ./mach package

and the resulting file size can be shown with:

    ls -lh obj-*/dist/firefox*.tar.bz2

## 6.1 Branches

The most relevant branch for the integration of Nuspell in Firefox for MOSS is
[nuspell-icu](https://github.com/nuspell/gecko-dev/commits/nuspell-icu). It is
based on
[nuspell-dev](https://github.com/nuspell/gecko-dev/commits/nuspell-dev), which
in its turn is based on
[nuspell](https://github.com/nuspell/gecko-dev/commits/nuspell).
See the individual commits for the work done. Since there are some remaining
issues, the branches have not yet been merged on purpose.

Some of the important refactoring commits are:
- ["Initial Nuspell integration"](https://github.com/nuspell/gecko-dev/commit/a90c414e11b0281f1f8b3366870fa5695a3ca39f#)
- ["Update comments in spellchecking code"](https://github.com/nuspell/gecko-dev/commit/9e726683c4a3cef01fd0e0b0fd66695f6ac9d822)
- ["Update glue and build scripts for Nuspell"](https://github.com/nuspell/gecko-dev/commit/727b981055cf49bc0068d418c00055eaf2f3f137)
- ["Update Nuspell unit tests and fix test runner"](https://github.com/nuspell/gecko-dev/commit/1a71db7b8d008c308210b1ff70afa854bab3e5c0)

## 6.2 Build process in general

1) In order to support building on [Pop! OS](https://en.wikipedia.org/wiki/Pop!_OS),
`python/mozboot/mozboot/bootstrap.py` needed to be extended. See
[addition in "Initial Nuspell integration"](https://github.com/nuspell/gecko-dev/commit/a90c414e11b0281f1f8b3366870fa5695a3ca39f#diff-d79d86e39e235ccc3fd505d0338c3fb1R176)

2) See ["ignore for git generated Python files"](https://github.com/nuspell/gecko-dev/commit/218fa192cfc4fac5e59de2ac771d136f30043b05) to ignore the following generated
Python files that have to remain outside of git:
* ipc/ipdl/ipdl/ipdl_lextab.py
* ipc/ipdl/ipdl/ipdl_yacctab.py

3) ["ICU updater now works also without Mercurial"](https://github.com/nuspell/gecko-dev/commit/e4c5422ea13545de9beb9e7c90df93bf4a88fd70) is a relevant improvement for people
working via git instead of Mercurial.

## 6.3 Updating Nuspell

An updater script has been added. To update the Nuspell source code, do:

    cd extensions/spellcheck/nuspell/
    ./update.sh nothrows

This will use a special branch of Nuspell that cannot throw any exceptions, as
is required by Firefox specifically. Other integrations of Nuspell, such as
Enchant and our command-line tool, do handle exceptions.

See ["removed unused finder for smaller lib"](https://github.com/nuspell/gecko-dev/commit/721acbe804f9135b3a8d9fcc2a863440f24d0953) to exclude the unused finder source
files.

## 6.4 Boost

Nuspell uses Boost at compile-time. The needed changes to add the Boost header
files to the build tree, via an update script, are found in
["Boost header files support"](https://github.com/nuspell/gecko-dev/commit/53ec65e790eaf63c0ed87f705a3801a43c0d31c8) in `nuspell-icu`.

## 6.5 Amending ICU configuration

Nuspell uses at compile and run-time the ICU library for Unicode information and
functionality. To minimize the file size of Firefox, Mozilla's developers have
tuned down the size of ICU. The following files influence the ICU config here:
- `intl/update-icu.sh`
- `intl/icu_sources_data.py`
- `intl/icu/data_filter.json`
- `config/external/icu/defs.mozbuild`

Note that in the JSON file, an `exclude` cannot be changed into an `include`.
See also
https://github.com/unicode-org/icu/blob/master/docs/userguide/icu_data/buildtool.md
and https://searchfox.org/mozilla-central/source/intl/icu/README.md

A build with altered configuration is done with:

    cd intl/
    export PYTHONPATH="/home/USERNAME/WORKSPACE/gecko-dev/python/mozbuild/"
    ./update-icu.sh https://github.com/unicode-org/icu.git release-67-1
    cd ..
    ./mach build

1) Two changes to ICU were relevant. The break iterator needed to be enabled in
order to activate `toTitle()`. Nuspell uses capitalization while checking for
the correct spelling of a word and when finding suggestions. This is
[non-trivial](https://en.wikipedia.org/wiki/Letter_case#Exceptional_letters_and_digraphs)
and to prevent differences in Nuspell behavior, only the ICU implementation is
used. This results in a small increase in size of Firefox. See also
["ICU with toTitle enabled"](https://github.com/nuspell/gecko-dev/commit/f85fbbd9c9b0a7f5867028e4bf035078a6ca4ed0)

2) Some unit tests and real-world dictionaries use non-UTF character encoding in
their files, such as ISO-8859-2, ISO-8859-15, etc. ICU can be reconfigured to
support these. However, this leads to greater increase of Firefox's file size.
Since Firefox already contains a Rust library called `encodings_rs` which
supports these character encodings, that functionality must be used. More on
this is found below.

Related tests are found in "Manual Non-ASCII user tests" above. for unit test
`extensions/spellcheck/nuspell/tests/unit/test_nuspell.js`, the related tests
are:
- `condition`
- `encoding`
- `fullstrip`
- `i54980`

Note that using `encodings_rs` requires a specific patch to be applied in the
Nuspell update script. This will amend the encoding conversion class.

## 6.6 Licenses

Commits regarding licensing are:
- ["added Nuspell license"](https://github.com/nuspell/gecko-dev/commit/de49b900ba9bf0db9a002a05368b6dfe0f0faa63)
- ["reundo nuspell license detail"](https://github.com/nuspell/gecko-dev/commit/a9172cbcad7ce385ed413cfa737befa0b3f4095a)
- ["updated license header"](https://github.com/nuspell/gecko-dev/commit/8db0c52af3e44c5cbeac940b0b4bbfdd5fab2c7a)

## 6.7 Lgpllibs

Initially, Nuspell was implemented inside of the XUL library and interacted
successfully with `encodings_rs`. Nuspell, which has an LGPL license, had to be
moved to the lgpllibs library. See `config/external/lgpllibs/`. This had the
following implications. The functionality of `encodings_rs` was no longer
accessible and the Mozilla's string class was not allowed to be used anymore.

The latter could be solved, but making `encodings_rs` accessible to the linker
for lgpllibs fell outside of the scope of the MOSS project as the implications
were too many. See also
["moved nuspell src to lgpllibs"](https://github.com/nuspell/gecko-dev/commit/65ed8ed63363d8a9f070bdf336076e250d92cbc2)

## 6.8 Remaining issues

The following issues remain to make the step from the current implementation of
Nuspell to a shippable implementation:
1. Make `encodings_rs` available to lgpllibs for the linker.
2. Explicitly expose ICU functionality only Needed by Nuspell from xul to lgpllibs.
3. Expose Nuspell symbols in lgpllibs for Windows DLL.
4. Minimize usage of Boost where possible and tune update script.
5. Investigate and, if needed, optimize some specific string operations.
6. Run fuzzing tests on Nuspell.
7. Add Catch2 unit tests to updater and build

## 6.9 Discussion for possible feature requests

1) Via Catch2 unit tests, the capitalization of Gecko can be tested and perhaps
could be used instead of toTitle from ICU. This would reduce the extra size.

2) Nuspell's finder locates dictionaries installed on a system by the user,
outside of Firefox. If, at a later stage, Mozilla would like use this, it can
use the finder functionality of Nuspell. This can replace the currently used `spellchecker.dictionary_path=/usr/share/hunspell` in `runprefs` or even pass
that setting to Nuspell's finder.

3) Firefox is shipped with the `en_US` dictionary and users can install
additional dictionaries. All of these dictionaries can also be installed by the
user on the system, outside of Firefox. When Firefox encounters identical
libraries, only one is offered to the user. Which one is offered is probably
non-deterministic nor is a specific tactic used, other than no duplicates. This
could be improved by preferring the dictionaries in Firefox over the
dictionaries installed on the system, or perhaps exactly the reverse.

# 7 Clean up

A build environment can be cleaned up with:

    sudo npm uninstall -g jsdoc@3.5.5
    sudo dpkg -P npm
    sudo apt-get autoremove
