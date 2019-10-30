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
    JUST.A.PDS po vb 255 27998
    ANOTHER.EXEC po fb 80 32720
    SOME.README ps fb 80 32720

#### Meaning of the 'words' in the file.

First word, SYSDSNAME. The name of the dataset
Second word, SYSDSORG. Currently supported: PS, PO (think folders and files)
Third word, SYSRECFM. VB or FB
Fourth Word, SYSLRECL. The logical record length of the dataset. 1-32760, usually 80 or 255
Fifth Word, SYSBLKSIZE. The blocksize
