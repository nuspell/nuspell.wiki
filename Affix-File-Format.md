# Description

Nuspell(5)  Nuspell needs at least two files to do spell checking for a
certain language.  One is a dictionary file containing words with optional
flags.  The other is an affix file containing some general settings and
definitions on how the flags affect the spell checking.  An optional file
is the personal dictionary file.  These file formats are described below.

# Personal dictionary file format

# Dictionary file format

Note: do **not** use a slash character `/` at the end of a word when that
word does not have any flags. This interferes with the parsing of the flags
and results in an error.

# Affix file format

Please see https://github.com/hunspell/hunspell/blob/master/docs/hunspell.5.md

Bellow is work in progress.


## 1 General affix file options

### Whitespace and comments

A character may not be a new line or a control character.

Whitespace must consist of, in random order, one of:
* one or more spaces with zero or more tabs
* one or more tabs with zero or more spaces

A comment must consist of:
1. one hash character `#`
2. followed by zero or more other characters

In an affix file, a line:
1. may be empty
2. may contain only whitespace
3. may contain only a comment
4. may contain whitespace followed by a comment
5. may contain an option
6. may contain an option followed by whitespace
7. may contain an option followed by whitespace and then followed by a comment
8. may not start with whitespace followed by an option

Note that:
1. a comment may contain whitespace, but that will not be mentioned as such
2. consecutive lines forming a table of options may not be interrupted by:
    1. empty lines
    2. lines with only whitespace
    3. lines with only whitespace followed by comment
    3. lines with only comment
    3. lines with other options


### 1.1 SET

`SET encoding`

If `SET` is not present, the default encoding is ISO8859-1.

### 1.2 FLAG

When the encoding of the file is UTF-8, set with `SET`, we strongly advise FLAG to be `UTF-8` or `long` and we discourage the use of single byte or double byte flags. 

### 1.3 COMPLEXPREFIXES

Questions: It is not used, deprecate this option? If deprecated, warn for usage of deprecated value?

### 1.4 LANG

It is only used in the examples below:

    hu/1%3a5.2.5-1/usr/share/hunspell/hu_HU.aff:LANG hu_HU
    it/1%3a5.2.5-1/usr/share/hunspell/it_IT.aff:LANG it_IT
    ko/0.6.4-1/usr/share/hunspell/ko.aff:LANG ko
    pt-pt/1%3a5.2.5-1/usr/share/hunspell/pt_PT.aff:LANG pt_PT
    sr/1%3a5.2.5-1/usr/share/hunspell/sr_RS.aff:LANG sr
    sr/1%3a5.2.5-1/usr/share/hunspell/sr_Latn_RS.aff:LANG sr-Latn


### 1.5 IGNORE

Questions: Below is usage that has been found. Not often used option. How does this perform with `Ⓡ`, `Ⓒ`, `℠`, or `™` or is that unrelated?

    ar/3.2-1/usr/share/hunspell/ar.aff:IGNORE ٌٍَُِّْـٰ
    bo/0.4.0-1/usr/share/hunspell/bo.aff:IGNORE ༵༷
    dz/0.1.0-1/usr/share/hunspell/dz.aff:IGNORE ༵༷
    uk/1%3a5.2.5-1/usr/share/hunspell/uk_UA.aff:IGNORE ́


### 1.6 AF

Questions: `AF` and `AM` are used mainly in Arabic, French, Croatian, Hungarian, Northern Sami and Icelandic. Can we give this a low priority for now? The tool `makealias` is a shell script, does it need to get upgraded to a platform independent script written in C++?


### 1.7 AM

Questions: As can be seen below, for Korean the option is used in a useless way. Warning for this? Should the number be minimally `1`?

    ko/0.6.4-1/usr/share/hunspell/ko.aff:AM 0


## 2 Affix file options for suggestions

### 2.x REP

## 3 Options for compounding

### 3.1 BREAK


Questions: Is the order important here? 
Answer: no.

## x Affix file other options

### CIRCUMFIX

### FORBIDDENWORD

### FULLSTRIP

### KEEPCASE

### ICONV

### OCONV

### LEMMA_PRESENT

### NEEDAFFIX

### PSEUDOROOT

### SUBSTANDARD

### WORDCHARS

### CHECKSHARPS

## MORPHOLOGICAL ANALYSIS

Morphological fields with the same key but different values can be added consecutively in the dictionary file:

    walk po:noun po:verb

Note: do **not** use a slash character `/` in these values as `po:noun / verb` will interfere with the parsing of the flags and result in an error. Also, do **not** combine in other ways such as `po:noun + verb`.



