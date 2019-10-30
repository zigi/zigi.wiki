# Minimal .zigi-folder

The minimal .zigi folder has one file: **dsn**

It contains only comments, but specifies the version number.

***

The file .zigi/dsn has at least the following info:

    # zigi v1.0 dsn-file 
    # Contains all datasets managed in git via zigi
    # Don't edit unless you know what you're doing :)

# .zigi-folder v1r1

    # zigi v1.1 dsn-file 
    # Contains all datasets managed in git via zigi
    # Don't edit unless you know what you're doing :)
    * po fb 80 32720
    JUST.A.PDS po vb 255 27998
    ANOTHER.EXEC po fb 80 32720
    SOME.README ps fb 80 32720

#### Meaning of the 'words' in the file.

    JUST.A.PDS po vb 255 27998
    |          |  |  |   |
    |          |  |  |   SYSBLKSIZE
    |          |  |  SYSLRECL
    |          |  SYSRECFM
    |          SYSDSORG
    SYSDSNAME

The '*' DSNAME is the _default_ for all datasets that are *not* mentioned in the rest of the dsn-file.

