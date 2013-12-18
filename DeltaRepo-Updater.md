Tool + python library for updating repositories with support for deltarepos.

## CLI Interface

### Repodata updating (User)

    updaterepo [--target CONTENTHASH] local_repo deltarepos_or_deltarepo

``remote_repo`` could be:
* **Deltarepos repository** - ``deltarepos/delaterepos.xml.xz`` exists
* **Delta repository** - ``repodata/repomd.xml`` with ``contenthash`` tag in format ``hash_old-hash_new`` exists

#### Options

* ``--only METADATA_TYPE`` - Update only this metadata. Could be specified multiple times. (E.g. ``--only primary --only filelists``)

### Delta repositories management  (Administrator)

``createdeltarepo [--no-deltarepos] old_repo new_repo deltarepos_directory``

* Make delta ``old_repo -> new_repo``. Store it to the ``deltarepos_directory``.
* By default, a record for the new deltarepo is added to the ``deltarepos_directory/deltarepos.xml.xz`` file (if the file doesn't exists, it is created).
* If ``--no-deltarepos`` option is used, then the ``deltarepos_directory/deltarepos.xml.xz`` is neither updated nor created.

``createdeltarepo --gendeltareposfile [--basedir BASEDIR] [-o FILE] deltarepos_directory [deltarepos_directory2 ...]``

* If ``BASEDIR`` is specified. Paths in output ``deltarepos.xml`` will be generated relatively to this directory.
* If ``FILE`` is specified, the output will be generated there.

## Internal implementation

### Delta repositories management (Administrator)

* Make temporary directory ``/tmp/deltarepo-XXXXXX/``
 * ``deltarepos_directory/`` could be public directory so it is better to do temporary directories somewhere else.
* Generate delta repository
* Move delta repository to the ``deltarepos_directory/``
* Update/Create ``deltarepos.xml.xz`` file

### Repodata updating (User)

* Analyze the ``local_repo``
 * Get ``contenthash``
 * Get the highest ``timestamp`` in the repodata.xml
 * Get the list of available metadata files (primary, filelists, ...)
* Try to download ``deltarepos/delaterepos.xml.xz`` or ``repodata/repomd.xml``.
* If delaterepos.xml.xz was downloaded:
 * Find the target contenthash, use the supplied CONTENTHASH or find out the most current.
 * Found appropriate delta or chain of deltas that have to be used.
 * Calculate expenses for this update (total downloaded size)
* When we have a list of deltas that has to be applied, download them - sequentially
 * Apply delta right after it is downloaded, simultaneously with downloading of the next delta.
* Done