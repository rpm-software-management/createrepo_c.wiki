## Definitely
* Refactoring: Rename constants of compression_wrapper module (e.g., CR_CW_COMPRESSION_SENTINEL -> CR_COMPRESSION_SENTINEL, etc.)
* [DeltaRepo](https://github.com/Tojaj/createrepo_c/wiki/DeltaRepo)
 * Somewhere store info if should generate sqlite (maybe?)
* [ModifyRepo](https://github.com/Tojaj/createrepo_c/wiki/ModifyRepo)

## Likely
* Refactor createrepo_c and mergerepo_c (split the main() into smaller functions).
* Python bindings for some of misc functions
* More tests
* Add acceptance tests (test based on comparison output of createrepo and createrepo_c with same arguments)
* Support for delta rpm (there is no deltarpm C API available yet)