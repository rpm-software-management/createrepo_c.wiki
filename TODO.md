## Definitely
* Finish implementation of new error reporting (via GError**)
* C implementation of modifyrepo

## Likely
* Refactor createrepo_c and mergerepo_c (split the main() into smaller functions).
* Python bindings for some of misc functions
* More tests
* Add acceptance tests (test based on comparison output of createrepo and createrepo_c with same arguments)
* Support for delta rpm (there is no deltarpm C API available yet)
* Rewrite/Refactor XML metadata parser (better error reporting, cleaner code)

## Maybe so, Maybe not. We’ll see
* Start using errno for error reporting in compression wrapper