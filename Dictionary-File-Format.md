Please read the page called [[Documentation]] first.

# 1 Format

A dictionary or .dic file is a word list. The first line contains a number of words. Then, each line contains a single word with optional meta-data about the word.


# 1.1 EBNF syntax

Below is an attempt to describe its syntax formally in EBNF.

```EBNF
dic = header, { word_line } ;

(*First line - header*)
header = number, [ blank space, reserved ], [ comment ], EOL ;

reserved = { any char - "#" } ;
comment  = "#", { any char } ;
number   = { digit } ;

(* Word entry *)
word line     = (wl with slash | wl no slash), EOL ;
wl with slash = word, "/", flag set, [ blank space, morphological fields ] ;
wl no slash   = word, [ tab, [ blank space ], morphological fields ] ;

word = { word char } ;
word char = (any char - tab - "/" ) | "\/" ;
(* any char including space, excluding TAB and EOL,
   and also slash must be escaped with backslash *)

flag set = ? ... ? ;
morphological fields = ? ... ? ;

any char = ? any char excluding EOL ? ;
digit = ? 0-9 ? ;
blank space = { " " | tab } ;
tabs = { tab } ;
tab = ? tab character ? ;
EOL = ? new line character ? ;
```

Defining it this way we allow space to be part of the word and tab to be a delimiter for the morphological fields. However, it is strongly discouraged to use spaces in the words, because that is not a single word, but two words i.e. those entries will never be hit since the input text is spell checked single word at a time.

The number at the top does not have to be exact to the number of words, it can be close approximation. For faster load times, it should be exact.

The encoding of the `.dic` should the same as the `.aff` and as noted in the command `SET <encoding>` in the aff. If it is UTF-8, it may contain byte order mark.

Note: do **not** use a slash character `/` at the end of a word when that
word does not have any flags. This interferes with the parsing of the flags
and results in an error.

Note: do **not** use a slash character `/` in morphological fields as `po:noun / verb` will interfere with the parsing of the flags and result in an error. Also, do **not** combine in other ways such as `po:noun + verb`.

# 1.2 Examples

The word list file may be as simple as this:

```
3
hello
friend
Git
NAME
```

or more complex:

```
# A line with only comment
5
one
two	po:number
three # comment at end of a line
four/T
friend/ABt po:noun
    # A line with whitespace and comment
```


# 2 Capitalization

Each word can be categorized in 5 disjunct categories:

- all lowercase (a.k.a. small case)
- Title case - first capital, rest small
- ALL UPPERCASE (a.k.a. capital case)
- miXeD case with first small (a.k.a. camel case)
- MixEd case with first capital (a.k.a. pascal case)

1. If lowercase word is present in the dictionary, its title case and uppercase variants should be accepted too.
2. If title case word is present, its uppercase variant should be accepted too.
3. If a camel or pascal case word is present, its uppercase variant should be accepted too.
4. On uppercase word, suffixes with lowercase should be accepted too.

To achieve 1 and 2, when we receive word in uppercase or title case, we can easily lower its casing and check for those variants. To achieve 3 and 4, we can not to that. For example, if we receive IPHONE, we may reduce it to IPhone, ipHOne, or maybe IpHone. Therefore, when we read the file and store it in memory, in memory we need to add second word knows as "hidden capitalized homonym".

The hidden homonym shares the same flags as the mixed case word and is stored in title case. The hidden homonym has one additional flag whose value is hard-coded. We can avoid adding this flag if we keep the hidden homonyms in separate table.

Example (assume that the flag Z is the flag for hidden homonyms):

```
iPhone/ABC
GitHub/zxc
------> will generate
iPhone/ABC
Iphone/ABCZ
GitHub/zxc
Github/zxcZ
```

If a mixed case word is present and its title case variant is present in the file with different flags, the second word should override the hidden homonym.

Example:

```
GitHub/zxc
Github/abc
---->
will generete the same, the hidden homonym Github/zxcZ should not be added.
```


# 3 Issues


## 3.1 Empty lines

Finding dictionary files with empty lines:

    cd ../misc-hunspell/1-support/packages
    find . -type f -name '*dic' -exec grep -Hc '^$' {} \;|grep -v ':0$'
    ./gl/1%3a5.2.5-1/usr/share/hunspell/gl_ES.dic:1
    ./ne/1%3a5.2.5-1/usr/share/hunspell/ne_NP.dic:1
    ./nl/1%3a5.2.5-1/usr/share/hunspell/nl_NL.dic:1
    ./ar/3.2-1/usr/share/hunspell/ar.dic:1
    ./hu/1%3a5.2.5-1/usr/share/hunspell/hu_HU.dic:2

Maintainers of these files should be notified to remove these unneeded empty lines. This will increase the quality of their process for creating dictionary files.


## 3.2 Comments

Finding dictionary files with comments:

    cd ../misc-hunspell/1-support/packages
    find . -type f -name '*dic' -exec grep -Hc '#' {} \;|grep -v ':0$'
    ./gl/1%3a5.2.5-1/usr/share/hunspell/gl_ES.dic:30
    ./da/1%3a5.2.5-1/usr/share/hunspell/da_DK.dic:1
    ./en-gb/1%3a5.2.5-1/usr/share/hunspell/en_GB.dic:10
    ./de-de-frami/1%3a5.2.5-1/usr/share/hunspell/de_DE_frami.dic:15
    ./an/0.2-2/usr/share/hunspell/an_ES.dic:10
    ./de-at-frami/1%3a5.2.5-1/usr/share/hunspell/de_AT_frami.dic:15
    ./ar/3.2-1/usr/share/hunspell/ar.dic:27
    ./hu/1%3a5.2.5-1/usr/share/hunspell/hu_HU.dic:1
    ./de-ch-frami/1%3a5.2.5-1/usr/share/hunspell/de_CH_frami.dic:15

Full comment lines should be avoided. Comments at the very end of lines with pound sign (#) are OK.


## 3.3 Correct word count

A script for inserting a line with word count into a dictionary file is:

    head dictionary-without-word-count.dic
    wc -l dictionary-without-word-count.dic|awk '{print $1}' > dictionary.dic
    cat dictionary-without-word-count >> dictionary.dic
    head dictionary.dic

## 3.4 Don't use tab as morpholgical field separator

    find -name *.dic | xargs readlink -f | uniq | xargs grep -Pl '^([^/\t]|\\/)+ +[a-z]{2}:' --color=auto
    
    ./gl/1%3a5.2.5-1/usr/share/hunspell/gl_ES.dic
    ./gl-es/13.10-1/usr/share/hunspell/gl_ES.dic
    ./br/0.12-2/usr/share/hunspell/br_FR.dic



## 3.5 Invalid UTF-8

    find . \( -name  *.dic -o -name *.aff \) -type f | xargs file -i | fgrep $'unknown\nbinary'
    
    ./packages/an/0.2-2/usr/share/hunspell/an_ES.dic:                      application/octet-stream; charset=binary
    ./packages/hu/1%3a5.2.5-1/usr/share/hunspell/hu_HU.aff:                text/plain; charset=unknown-8bit
    ./packages/pt-br/1%3a5.2.5-1/usr/share/hunspell/pt_BR.dic:             text/plain; charset=unknown-8bit

an_ES and pt_BR are ISO 8859-1, and hu_HU.aff has invalid UTF-8 in comments and flag vectors.
