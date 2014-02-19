## Related options

* ``--deltas``
* ``--oldpackagedirs=OLDPACKAGE_PATHS`` paths to look for older pkgs to delta against
* ``--num-deltas=NUM_DELTAS`` the number of older versions to make deltas against
* ``--read-pkgs-list=READ_PKGS_LIST`` output the paths to the pkgs actually read useful with ``--update``
* ``--max-delta-rpm-size=MAX_DELTA_RPM_SIZE`` max size of an rpm that to run deltarpm against (in bytes)

## Behavior

    # ./ is empty directory
    createrepo --delta .

empty ``drpms/`` directory is created

empty ``prestodelta`` metadata are generated (and present in ``repomd.xml``)

    # "./" is empty directory
    # "../myold/" contains sos-1.8-[69].fc11.noarch.rpm
    createrepo --delta --oldpackagedirs ../myold/ .

When ``drpms/`` directory exists, its content is reused - ``prestodelta`` metadata are generated

    createrepo --delta .

When ``drpms/`` directory exists, its content is reused - ``prestodelta`` metadata are generated