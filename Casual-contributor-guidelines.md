# 1 Opening issues

Everyone on the Earth is welcome to open an issue about Nuspell in the GitHub issue tracker. The issues can be of three types:

1. Bug reports
2. Change requests or feature requests
3. Others, such as questions


## 1.1 Reporting bugs

When reporting a bug you must tell us the state of your system and the steps to reproduce the bug. For the state please specify the following:

1. OS and its version
2. Nuspell version or commit hash
3. Be very specific about the used dictionary
	- E.g. I use en-GB dictionary that ships as a package hunspell-en-gb with Ubuntu 16.04
4. Whether the bug appears with the nuspell command line app or it appears within some other application (Firefox, LibreOffice).

Then tell us:
* The steps to reproduce.
* What is the bugged behavior.
* What was the desired behavior.

## 1.2 Change or feature requests

If you want current behavior to get changed, please explain how do you want it changed. If it's completely new, please explain it how do you want it, as verbose as possible.


## 1.3 Other issues

If you have just questions or some other type of issue, you have the freedom to ask it in any way. Try to be as verbose as possible.

Note that any issues relating to the content of dictionary or file  should be reported to the respective [[maintainer|Dictionaries and Contacts]].


# 2 Sending patches (pull requests)

If you want to propose an actual code modification, we suggest first to open an issue before you start to write the code. See the guide above.

After that, we follow the standard  GitHub procedure for pull requests: fork, clone the fork, create new branch, commit in the new branch, push, and open the pull request. You should generally branch off master.


## 2.1 API stability

- Attempts will be made to keep (source-level) backward compatibility of the API between major versions.
- API compatibility will be kept among minor versions.
- ABI compatibility will break between major versions and the soname will get updated.
- ABI compatibility will be kept among minor versions. 


# 3 Code of conduct

Code of conduct is a set of rules concerning the social behavior in a group. All contributors to Nuspell should follow the [GitHub community guidelines](https://help.github.com/articles/github-community-guidelines/).
