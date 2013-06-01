## Definitely
* Finish implementation of new error reporting (via GError**)
 * Currently only misc modules is missing.
* New parser for REPOMD (take the one from librepo)
* Refactor repomd module
* Python: Intelligent error handling (for some cr_Error codes (CRE_NOFILE, ...) return build-in Python exceptions)
* [DeltaRepo](https://github.com/Tojaj/createrepo_c/wiki/DeltaRepo)
* Profile and optimize dumping
 * Mergerepo_c dumping (compressing) each file separately (primary, filelists, other)
* C implementation of modifyrepo

## Likely
* Refactor createrepo_c and mergerepo_c (split the main() into smaller functions).
* Python bindings for some of misc functions
* More tests
* Add acceptance tests (test based on comparison output of createrepo and createrepo_c with same arguments)
* Support for delta rpm (there is no deltarpm C API available yet)
* Rewrite/Refactor XML metadata parser (better error reporting, cleaner code)