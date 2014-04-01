## Definitely
* Refactoring: Rename constants of compression_wrapper module (e.g., CR_CW_COMPRESSION_SENTINEL -> CR_COMPRESSION_SENTINEL, etc.)
* Full support for weak deps
 * Loading of weak deps from rpm
 * Loading of weak deps from XML
* Support for delta rpm (there is no deltarpm C API available yet)
* Small refactoring: Internal createrepo_c function mark with static modificator

## Likely
* Refactor createrepo_c and mergerepo_c (split the main() into smaller functions).
* Python bindings for some of misc functions
* More tests
* Add acceptance tests (test based on comparison output of createrepo and createrepo_c with same arguments)