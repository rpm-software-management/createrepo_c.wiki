Set of tools that generate/merges differences between an old and
a new version of a repodata.

## Idea

* Repodata could be pretty big (dozens or hundreds of megabytes).
* Changes between two versions of repodata could be very small
(a single deleted package).
* Let's make a tool that could detect changes between two repodatas,
generate its delta (diff) + tool that could apply this delta
on the old repodata.

## Design ideas

* Be a maximal compatible.
 * Avoid significant changes in the repomd.xml or other repodata files.
* Repodelta delta itself is a repository.

## DeltaRepo

File structure of a single delta repo looks like:

    repodata/
      |-primary.xml.gz
      |-filelists.xml.gz
      |-other.xml.gz
      |-removed.xml.gz
      |-repomd.xml

Where primary, filelists and other are in classical format but
their content is composed only from changed or added packages.

removed.xml will be described bellow.

### removed.xml.gz

This file contains:

 * Packages that were changed or removed.
 * Repodata files (files listed in repomd.xml) that were removed.

Example:

    <?xml version="1.0" encoding="UTF-8"?>
    <removed>
      <package>
        <pkgId>a01b374611254a09da92d1a5f3e05bdd</pkgId>
        <location_href>packages/b/bar.rpm</location_href>
        <location_base>http://barserver.com/repo/os</location_href>
      </package>
      <package>
        <pkgId>a6a15dd145cea20c0195f9c609d2742e</pkgId>
        <location_href>packages/f/foo.rpm</location_href>
      </package>
      <file>
        <location_href>repodata/pkgorigins.gz</location_href>
      </file>
    </removed>

**TODO:** Relax NG schema

### repomd.xml

Classical repomd.xml file where revision is **deltarepoid**.

### RepoId

RepoId is an identifier of a repository.

It is a SHA256 hash calculated from all packages in repository.

Calculation algorithm:

    pkgids = []
    for pkg in repo:
      pkgids.append("%s%s%s", pkg.pkgId, pkg.location_href, pkg.location_base)
    pkgids.sort()
    repoid = sha256()
    for pkgid in pkgids:
      repoid.update(pkgid)
    return repoid.hexdigest()

### DeltaRepoId

DeltaRepoId is an identifier (checksum) of a DeltaRepo.

*repoid_of_old_repo-repoid_of_new_repo*

Eg: ``5a8e6bbb940b151103b3970a26e32b8965da9e90a798b1b80ee4325308149d8d-b8d60e74c38b94f255c08c3fe5e10c166dcb52f2c4bfec6cae097a68fdd75e74``

## Extra repodata files

Extra repodata files are files except of:
* primary.xml
* filelists.xml
* other.xml
* primary.sqlite
* filelists.sqlite
* other.sqlite
* repomd.xml

Example of extra repodata files:
* comps.xml
* deltainfo
* pkgorigins
* prestodelta.xml

For this files no delta is generated!

If extra file were removed, it will be listed in removed.xml.

If extra file were added, it will be included in DeltaRepo.

If extra file were changed, it will be listed in removed.xml and new version included in DeltaRepo.

TODO: In future, maybe use diff tool and only include diff, insted of full file.

## Integration to the current repodata

Tree structure:

    mirror/
      +-deltarepos
      |   +-ei7as764ly-043fds4red2
      |   |   |-primary.xml
      |   |   |-filelists.xml
      |   |   |-other.xml
      |   |   |-removed.xml
      |   |   |-repomd.xml
      |   |
      |   +-0w78as1r9r-043fds4red2
      |       |- ...
      |
      +-Packages
      |   |- ...
      |
      +-repodata
          |-primary.sqlite.bz2
          |-primary.xml.gz
          |-filelists.sqlite.bz2
          |-filelists.xml.gz
          |-other.sqlite.bz2
          |-other.xml.gz
          |-deltarepo.xml.bz2
          |-repomd.xml

**Notes:**
* deltarepos/ dir is outside of repodata/ intentionally. (Someone recursively download repodata by wget isn't probably interested in deltas)