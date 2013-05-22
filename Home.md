## Createrepo_c

Createrepo_c is a C implementation of the [createrepo](http://createrepo.baseurl.org/) tool and simultaneously a C library for manipulation with a repodata.
Createrepo_c provides Python bindings too, so could be easily used instead of [yum library](http://yum.baseurl.org/) for certain kinds of manipulations with repodata.

#### Pros:
* **Speed** - Implementation in C has a massive positive impact to the speed.
* **Compatibility** - Createrepo_c tries to be as much compatible as possible (100% compatibility is our goal). But there could be some little differences - Check [README.md](https://github.com/Tojaj/createrepo_c/blob/master/README.md) - _"Differences in behavior between createrepo_c and createrepo"_ part for details.

#### Cons: 
* **Doesn't support deltarpm packages yet** - C API for deltarpm is not available so there is no straight (proper) way to implement deltarpm support (Call an external program from a library is definitely NOT considered to be a straight way!).

## Development with createrepo_c library

* Functions, types and macros in header files are commented in [Doxygen](http://www.stack.nl/~dimitri/doxygen/) style.
* To generate documentation during building use ``make doc``.

### Topics

* [Createrepo_c Error Reporting](https://github.com/Tojaj/createrepo_c/wiki/Createrepo_c-Error-Reporting)

### Examples
Could be found at [examples directory](https://github.com/Tojaj/createrepo_c/tree/master/examples)
* [Python examples](https://github.com/Tojaj/createrepo_c/tree/master/examples/python)
* C examples - Not ready yet

## Development of createrepo_c library
* [TODO](https://github.com/Tojaj/createrepo_c/wiki/TODO) - My personal TODO