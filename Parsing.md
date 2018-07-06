# Introduction

The next version of Hunspell, called Nuspell, will not support parsing of files other than plain text files. In order to support spell checking of files in other formats, parsing needs to be done via an external command line tool or spell checking needs to be integrated into the [editor](https://en.wikipedia.org/wiki/Text_editor) or [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment). That spell checking will no longer support non-plain text formats, is that there are many flavors and dialects to support. Most of these are already supported in syntax highlighting and is therefore beyond the scope of spell checking. This document provides an overview of parsers for these purposes.


# Markup languages


## Markdown

Parsers for [Markdown](https://en.wikipedia.org/wiki/Markdown) are:
* TODO
* TODO

## reStructuredText

Parsers for [reStructruredText](https://en.wikipedia.org/wiki/ReStructuredText) are:
* TODO
* TODO


## HTML

Parsers for [HTML](https://en.wikipedia.org/wiki/HTML) are:
* https://packages.debian.org/stable/w3m `sudo apt-get install w3m; w3m -dump file.html > file.txt`
* https://packages.debian.org/stable/html2text `sudo apt-get install html2latex; html2text file.html > file.txt`


## XML

Parsers for [XML](https://en.wikipedia.org/wiki/XML) are:
* TODO
* TODO


## SGML

Parsers for [SGML](https://en.wikipedia.org/wiki/SGML) are:
* TODO
* TODO

# Print formats

## PDF

Parsers for [PDF](https://en.wikipedia.org/wiki/PDF) are:
* https://packages.debian.org/stable/poppler-utils `sudo apt-get install poppler-utils; pdftotext file.pdf`
* https://packages.debian.org/stable/python-pdfminer `sudo apt-get install python-pdfminer; pdf2txt file.pdf > file.txt`

## PostScript and EPS

TODO