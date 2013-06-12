## Definitely
* Python: Bindings for compression_wrapper module
* Python: Intelligent error handling (for some cr_Error codes (CRE_NOFILE, ...) return build-in Python exceptions)
* [DeltaRepo](https://github.com/Tojaj/createrepo_c/wiki/DeltaRepo)
 * Checksums in repomd depend on checksum in new repo
 * Somewhere store info if should generate sqlite (maybe?)
* Optimize dumping (Createrepo_c + Mergerepo_c)
 * Compress files (primary_db, filelists_db, other_db) in threads.
 * Run cr_repomd_record_fill in threads.
* C implementation of modifyrepo

## Likely
* Refactor createrepo_c and mergerepo_c (split the main() into smaller functions).
* Python bindings for some of misc functions
* More tests
* Add acceptance tests (test based on comparison output of createrepo and createrepo_c with same arguments)
* Support for delta rpm (there is no deltarpm C API available yet)
* Rewrite/Refactor XML metadata parser (better error reporting, cleaner code)