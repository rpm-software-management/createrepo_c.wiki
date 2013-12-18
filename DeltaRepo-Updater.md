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

``createdeltarepo [--targetrepo TARGET_REPO] old_repo new_repo deltarepos_directory``

* Make delta ``old_repo -> new_repo``. Store it to the ``deltarepos_directory``.
* If ``TARGET_REPO`` is specified, appens the new deltarepo's record to the ``TARGET_REPO``'s ``deltarepos.xml`` and regenerate ``repomd.xml`` of the ``TARGET_REPO`` (because of ``deltarepos.xml`` has been changed).

``createdeltarepo --gendeltareposfile [--basedir BASEDIR] [-o FILE | --targetrepo TARGET_REPO] deltarepos_directory [deltarepos_directory2 ...]``

* If ``BASEDIR`` is specified. Paths in output ``deltarepos.xml`` will be generated relatively to this directory.
* If ``FILE`` is specified, the output will be generated there. If ``TARGET_REPO`` is specified, then the generated ``deltarepos.xml`` will be appended to the repo (or overwritten if deltarepos.xml already exists). And the ``repomd.xml`` of the TARGET_REPO will be regenerated.

## Python interface

## Notes

* Deltarepo library/tool has to ignore metadata with type "deltarepos". Otherwise there could be a "Chicken or the egg" problem.