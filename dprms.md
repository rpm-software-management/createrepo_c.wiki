## Related options

* ``--deltas``
 * Default value: ``False``
* ``--oldpackagedirs=OLDPACKAGE_PATHS`` paths to look for older pkgs to delta against
 * Can be specified multiple times!
 * Default value: ``[]``
* ``--num-deltas=NUM_DELTAS`` the number of older versions to make deltas against
 * Default value: ``1``
* ``--read-pkgs-list=READ_PKGS_LIST`` output the paths to the pkgs actually read useful with ``--update``
* ``--max-delta-rpm-size=MAX_DELTA_RPM_SIZE`` max size of an rpm that to run deltarpm against (in bytes)
 * Default value: ``100000000``

## createrepo behavior

    # ./ is empty directory
    createrepo --delta .

empty ``drpms/`` directory is created

empty ``prestodelta`` metadata are generated (and present in ``repomd.xml``)

---

    # "./" is empty directory
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ .

empty ``drpms/`` directory is created

empty ``prestodelta`` metadata are generated (and present in ``repomd.xml``)

---

    # "./" contains sos-1.8-10.fc11.noarch.rpm
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ .

``drpms/`` directory contains ``sos-1.8-9.fc11_1.8-10.fc11.noarch.drpm``

``prestodelta`` contains 1 record for the file in ``drpms/``

---

    # "./" contains sos-1.8-10.fc11.noarch.rpm
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ --num-deltas=2 .

``drpms/`` directory contains ``sos-1.8-6.fc11_1.8-10.fc11.noarch.drpm`` and ``sos-1.8-9.fc11_1.8-10.fc11.noarch.drpm``

``prestodelta`` contains 2 records for the files in ``drpms/``

---

    # "./" contains sos-1.8-10.fc11.noarch.rpm
    # "drpms/" contains sos-1.8-[69].fc11_1.8-10.fc11.noarch.drpm from previous run
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ --num-deltas=1 .


``drpms/`` directory contains ``sos-1.8-6.fc11_1.8-10.fc11.noarch.drpm`` and ``sos-1.8-9.fc11_1.8-10.fc11.noarch.drpm``

``prestodelta`` contains 2 records for the files in ``drpms/``

---

    # "./" contains ONLY "drpms/" directory and no files
    # "drpms/" contains sos-1.8-[69].fc11_1.8-10.fc11.noarch.drpm from previous run
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ --num-deltas=1 .


``drpms/`` directory contains ``sos-1.8-6.fc11_1.8-10.fc11.noarch.drpm`` and ``sos-1.8-9.fc11_1.8-10.fc11.noarch.drpm``

``prestodelta`` contains 2 records for the files in ``drpms/``

``primary.xml`` contains no packages

---

    # "./" contains "sos-1.8-14.fc11.noarch.rpm"
    # "drpms/" contains sos-1.8-[69].fc11_1.8-10.fc11.noarch.drpm from previous run
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ --num-deltas=1 .


``drpms/`` directory contains ``sos-1.8-6.fc11_1.8-10.fc11.noarch.drpm`` and ``sos-1.8-9.fc11_1.8-10.fc11.noarch.drpm`` and ``sos-1.8-9.fc11_1.8-14.fc11.noarch.drpm``

New ``prestodelta`` metadata contains 3 records for the files in ``drpms/``

The old ``prestodelta`` file is still available in ``repodata/`` directory, but not referenced by ``repomd.xml`` any more. **<- Createrepo bug**

## createrepo workflow

    main() (./genpkgmetadata.py)
    +-- MetaDataGenerator.doPkgMetadata() (./createrepo/__init__.py)
       +-- MetaDataGenerator._do_delta_rpm_package() (./createrepo/__init__.py)

### Notes:

* New rpm files bigger then ``max_delta_rpm_size`` are skiped
* Old rpm files bigger then ``max_delta_rpm_size`` are skiped
* To be candidate for delta, the new and old package must:
 * have the same name and arch
 * not be exactly the same
 * the old package must has got less version (NVR)
* For valid packages ``deltarpms.create_drpm`` is called