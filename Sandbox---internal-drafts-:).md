Some ideas – not sure where/how you’d like to track these

 
1. Reduce the number of times that update_repo_metadata has to be called as it takes a long time, especially 
   for large repositories.
    a. On entry that is fine as zigi needs to check for updates.
    b. After that no need to redo unless the user edits a file and in that case the tag can be done programmatically.
    c. Since the idea of Git is that each user has their own local repository the likelihood of anyone else making
       a change is minimal at best.
    d. Provide a Check command (or some other name) to re-drive update_repo_metadata on demand.
2. Get to the ISPF tutorial for Getting Started and Common Scenarios - both are tbd for now
3. Support for mixed binary/text members in a single PDS **Done**
4. Figure a way with merge to identify the updated elements so that we can do a selective update of the z/OS
   datasets as we do for pull
5. Get the Undo working (for files, PS datasets, and PDS members). Should work on both Modified and Ready to commit.
6. Delete obsolete code and comments.
7. Probably many other things I can't think of right now.


 

Note for 2.0 – can you please review all the ISPF tutorial panels for content, etc. and I suspect there may be more names for the ZIGIHAU (author/contributor) tutorial panel.

 

Note 2: I looked at the UNDO routine and it will need to be updated to use usssafe instead of the translation for special chars for the member name. Also need to be updated to do a selective refresh.

 

Some development standards that I’ve tried to follow – perhaps we should put these on a wiki and elaborate on them:

1.	When doing something multiple times in rexx create a subroutine for consistency that is accessed as a function if possible
2.	Use REXXFORM 3 2 ( CI to cleanly format the code and also double check for do/select/end mismatch
3.	ISPF Panels have a body that is 22 records deep and 80 characters wide to fit the most basic 3270-2 terminal.
4.	ISPF Panels support point-and-shoot where it makes sense, that includes table row selections
5.	Every ISPF Panel, including specific popups have a help (tutorial panel).
6.	Table rows have a row selection of / to display a row selection option popup where it makes sense
7.	Menu panels (most) have a command of O that display a popup of available commands for that panel
8.	Panel rexx is used for validation in some cases
9.	Standard OMVS, ISPF and REXX services are used so that zigi can be installed at any site with the only pre-req of git
10.	ISPF Panel menu bars are not used – the reason is that most of them use special characters that cause a problem in the ebcdic/ascii process resulting in the panels becoming corrupt
    a.	Could be fixed with some work



     