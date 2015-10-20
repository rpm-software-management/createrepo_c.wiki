## Createrepo_c

Createrepo_c is a C implementation of the classical [Createrepo](http://createrepo.baseurl.org/) tool and simultaneously a C library for manipulation with a repodata.
Createrepo_c provides Python bindings too, so could be easily used instead of [yum library](http://yum.baseurl.org/) for certain kinds of manipulations with repodata.

#### Highlights:
* **Speed** - Implementation in C has a massive positive impact to the speed.
* **Compatibility** - Createrepo_c tries to be as much compatible as possible (100% compatibility is goal). But there could be some little differences - Check the [README.md](https://github.com/Tojaj/createrepo_c/blob/master/README.md) - _"Differences in behavior between createrepo_c and createrepo"_ for details.

## Development with createrepo_c library

Createrepo_c is not only C implementation of the classical Createrepo. It is also a library providing C and Python API as well.

* Check out some [example scripts](https://github.com/Tojaj/createrepo_c/tree/master/examples/python) which use the Createrepo_c python bindings.
* Interested in the latest reference documentation? Build the sources and use ``make doc`` to generate both, C and Python, documentation to the ``doc/`` subdir.
 * C header files are documented by the [Doxygen](http://www.stack.nl/~dimitri/doxygen/) style
 * Python bindings uses a [Sphinx](http://sphinx-doc.org/)
 * Thanks to this commenting approach, you have a documentation always at hand (in C header files/via python help() function)

### Some specific topics

* [Createrepo_c Error Reporting](https://github.com/Tojaj/createrepo_c/wiki/Createrepo_c-Error-Reporting)

### Examples
Could be found at [examples directory](https://github.com/Tojaj/createrepo_c/tree/master/examples)
* [Python examples](https://github.com/Tojaj/createrepo_c/tree/master/examples/python)
* C examples - Look at the [createrepo_c](https://github.com/Tojaj/createrepo_c/blob/master/src/createrepo_c.c) or [mergerepo_c](https://github.com/Tojaj/createrepo_c/blob/master/src/mergerepo_c.c) sources :)

## Links

* [Createrepo_c Homepage](http://rpm-software-management.github.io/createrepo_c/) 
* [Createrepo_c Sources](https://github.com/Tojaj/createrepo_c)
* [Createrepo_c Wiki](https://github.com/Tojaj/createrepo_c/wiki)
* [Createrepo_c Bugs](https://bugzilla.redhat.com/buglist.cgi?bug_status=NEW&bug_status=ASSIGNED&bug_status=MODIFIED&bug_status=VERIFIED&component=createrepo_c&query_format=advanced)
* Classical [Createrepo](http://createrepo.baseurl.org/)

## Development of the Createrepo_c library
* [TODO](https://github.com/Tojaj/createrepo_c/wiki/TODO) - My personal TODO
* [Online Documentation Update Workflow](https://github.com/Tojaj/createrepo_c/wiki/Online-Documentation-Update-Workflow)
* [Release Guide](https://github.com/rpm-software-management/createrepo_c/wiki/Release-Guide)