## Goals

* Avoid a residual `.repodata` directory ([issue](https://github.com/Tojaj/createrepo_c/issues/2))
* Enable to multiple createrepo_c processes to generate data to the same output directory.

## Current state

* Createrepo_c try to create a `.repodata` dir in the output directory. If success, it continues to run and generates data to the directory.
 * If SIGTERM arrives, the directory is removed and process terminated.
 * If other signals arrives, the process is terminated, the directory persists. <- This is not good

## XXX