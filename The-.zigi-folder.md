# Minimal .zigi-folder

The minimal .zigi folder has one file: **dsn**

It contains only comments, but specifies the version number.

***

The file .zigi/dsn has at least the following info:

    # zigi v1.0 dsn-file 
    # Contains all datasets managed in git via zigi
    # Don't edit unless you know what you're doing :)

The following can be added:

    SYSDSNAME=JUST.A.PDS,SYSRECFM=VB,SYSDSORG=PO,SYSLRECL=255,SYSBLKSIZE=27998
    SYSDSNAME=ANOTHER.EXEC,SYSRECFM=FB,SYSDSORG=PO,SYSLRECL=80,SYSBLKSIZE=32720

#### SYSDSNAME
The name as present in the repo. Will be preifxed with your chosen PREFIX.

#### SYSRECFM
Can be VB or FB

#### SYSDSORG
Currently supported: PS, PO

#### SYSLRECL
The logical record length for the dataset. 1-32760

#### SYSBLKSIZE
Blocksize. You know the drill...