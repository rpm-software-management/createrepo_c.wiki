## Usage examples

``modifyrepo bar rpms_sss/repodata/``

* Add new record with type ``bar``
* Add gz compressed file ``bar.gz`` into the repodata/ dir

``modifyrepo --mdtype=foo bar rpms_sss/repodata/``

* Add new record with type ``foo``
* Add gz compressed file ``bar.gz`` into the repodata/ dir

## Pitfalls of classical modifyrepo

* ``<open-size>`` element of the newly added record is missing (not generated at all).
* When adding already compressed file, the file is added uncompressed but its original compression suffix persists! (This is very confusing and in fact - pretty illogical)
 * Usage of ``--no-compress`` doesn't fix this misbehavior
* ``--remove`` behavior depends on current working directory. When ``--remove`` is used, modifyrepo try to remove specified file by path that is stored in repomd.xml (e.g. ``repodata/primary.xml``). So when modifyrepo is running from different working directory (e.g. one level up or directly in repodata/ dir) then although the record from repomd.xml is removed, the file physically still exists.

## Features of the modifyrepo_c

* Autodetect compressed file and doesn't try to compress it again or even decompress it.
* 