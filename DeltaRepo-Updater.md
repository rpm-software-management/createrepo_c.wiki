Tool + python library for updating repositories with support for deltarepos.

## CLI Interface

### Repo updating (User)

    updaterepo local_repo remote_repo

``remote_repo`` could be:
* ***what*** - *how to identify this case*
* **Regular repository without deltas** - path ``deltarepos/deltarepos.xml.xz`` doesn't exist on the mirror
* **Regular repository with deltas** - path ``deltarepos/deltarepos.xml.xz`` exists on the mirror
* **Delta repository** - ``contenthash`` tag with format ``hash_old-hash_new`` in ``repomd.xml`` 

#### Options

* ``--only METADATA_TYPE`` - Update only this metadata. Could be specified multiple times. (E.g. ``--only primary --only filelists``)

### Delta repo generation (Administrator)

``createdeltarepo [--no-deltarepos] old_repo new_repo deltarepos_directory``

* Make delta ``old_repo -> new_repo``. Store it to the ``deltarepos_directory``.
* By default, a record for the new deltarepo is added to the ``deltarepos_directory/deltarepos.xml.xz`` file (if the file doesn't exists, it is created).
* If ``--no-deltarepos`` option is used, then the ``deltarepos_directory/deltarepos.xml.xz`` is neither updated nor created.

``createdeltarepo --gendeltareposfile [--basedir BASEDIR] [-o FILE] deltarepos_directory [deltarepos_directory2 ...]``

* If ``BASEDIR`` is specified. Paths in output ``deltarepos.xml`` will be generated relatively to this directory.
* If ``FILE`` is specified, the output will be generated there.
