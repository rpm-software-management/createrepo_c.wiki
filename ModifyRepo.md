## Usage examples

    modifyrepo bar rpms_sss/repodata/

* Add new record with type ``bar``
* Add gz compressed file ``bar.gz`` into the repodata/ dir


    modifyrepo --mdtype=foo bar rpms_sss/repodata/

* Add new record with type ``foo``
* Add gz compressed file ``bar.gz`` into the repodata/ dir

## Pitfalls of classical modifyrepo

* <open-size> element of the new record is missing (not generated at all)
* When adding already compressed file, the file is added uncompressed but its original compression suffix persists! (This is very confusing and in fact - pretty illogical)
 * Usage of ``--no-compress`` doesn't fix this misbehavior
