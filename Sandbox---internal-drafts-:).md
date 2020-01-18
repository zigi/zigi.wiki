Some ideas – not sure where/how you’d like to track these

 

    Reduce the number of times that the update_repo_metadata has to be called as it takes a long time for large repositories
        On entry that is fine as it checks for updates done outside of zigi
        After that no need to redo unless the user edits a file and in that case the tag can be done programmatically instead of via the update_repo_metadata
        Since the idea of git is that each user has their own local repository the likelihood of anyone else changing is minimal at best
        Provide a check command (pick a name other than refresh) to re-drive update_repo_metadata on demand
    Get to the ISPF tutorial for Getting Started and Common Scenarios – both are tbd for now
    Support for mixed binary/text members in a single partitioned dataset
    Figure a way on a merge to only do a selective refresh of the z/OS datasets (the selective on pull is working very well imho)
    Get your UNDO process working
    Delete some of the commented/obsolete code to have cleaner code
    Probably many other things I can’t think of 

 

Note for 2.0 – can you please review all the ISPF tutorial panels for content, etc. and I suspect there may be more names for the ZIGIHAU (author/contributor) tutorial panel.

 

Note 2: I looked at the UNDO routine and it will need to be update to use usssafe instead of the translation for special chars for the member name. Also need to be updated to do a selective refresh.

 

Some development standards that I’ve tried to follow – perhaps we should put these on a wiki and elaborate on them:

 

    When doing something multiple times in rexx create a subroutine for consistency that is accessed as a function if possible
    Use REXXFORM 3 2 ( CI to cleanly format the code and also double check for do/select/end mismatch
    ISPF Panels have a body that is 22 records deep and 80 characters wide to fit the most basic 3270-2 terminal.
    ISPF Panels support point-and-shoot where it makes sense, that includes table row selections
    Every ISPF Panel, including specific popups have a help (tutorial panel).
    Table rows have a row selection of / to display a row selection option popup where it makes sense
    Menu panels (most) have a command of O that display a popup of available commands for that panel
    Panel rexx is used for validation in some cases
    Standard OMVS, ISPF and REXX services are used so that zigi can be installed at any site with the only pre-req of git
    ISPF Panel menu bars are not used – the reason is that most of them use special characters that cause a problem in the ebcdic/ascii process resulting in the panels becoming corrupt
        Could be fixed with some work
     