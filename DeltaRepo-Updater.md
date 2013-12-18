Tool + python library for updating repositories with support for deltarepos.

## CLI Interface

### Repo updating (User)

    updaterepo [options] local_repo remote_repo

#### Options

* ``--only METADATA_TYPE`` - Update only this metadata. Could be specified multiple times. (E.g. ``--only primary --only filelists``)

### Delta repo generation (Administrator)

    createdeltarepo [options] [--targetrepo TARGET_REPO] old_repo new_repo deltarepos_directory

Make delta ``old_repo -> new_repo``. Store it to the ``deltarepos_directory``. Append the new deltarepo's record to the ``TARGET_REPO``'s ``deltarepos.xml`` and regenerate ``repomd.xml`` of the ``TARGET_REPO`` (because of ``deltarepos.xml`` has been changed).

    createdeltarepo --gendeltarepos [--targetrepo TARGET_REPO] deltarepos_directory [deltarepos_directory2 ...]

    -o FILE            Output file

## Python interface

## Notes

* deltarepos could be 