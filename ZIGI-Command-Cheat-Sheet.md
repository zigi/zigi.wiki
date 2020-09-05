The z/OS ISPF Git Interface bringing the world of Git to the z/OS
Developers.

<table>
<thead>
<tr class="header">
<th><strong>Comments</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong><u><br />
</u>Primary Commands</strong></td>
</tr>
<tr class="even">
<td>Primary command characters <u>underlined</u> and <strong>bold</strong> signify abbreviation</td>
</tr>
<tr class="odd">
<td>Type HELP (F1) to display tutorials</td>
</tr>
<tr class="even">
<td><strong>Line Commands</strong></td>
</tr>
<tr class="odd">
<td>Placing the cursor on a row and pressing ENTER selects the member</td>
</tr>
</tbody>
</table>

| **Local Repositories Primary Commands** |                                                    |
|-----------------------------------------|----------------------------------------------------|
| **Command**                             | **Description**                                    |
| <u>**Cl**one</u>                        | Makes a local copy of a remote repository          |
| <u>**Cr**eate</u>                       | Creates a local repository                         |
| <u>**SS**H</u>                          | Views your SSH public key                          |
| <u>**CONF**ig</u>                       | Views/Updates configuration settings               |
| <u>**GITH**elp</u>                      | Interactive Git help (man pages)                   |
| <u>**F**ind</u>                         | Finds string in the table                          |
| **<u>O</u>**                            | Displays a pop-up assist panel of primary commands |
| <u>**S**elect</u>                       | Selects a repository                               |
| <u>**S**ort</u>                         | Sorts the table                                    |

| **Local Repositories – Line Selections** |                                                 |
|------------------------------------------|-------------------------------------------------|
| **Command**                              | **Description**                                 |
| **I**                                    | Displays information about the repository       |
| **S**                                    | Selects a repository to work with (open it)     |
| **V**                                    | Views the repositories OMVS filesystem          |
| **D**                                    | Deletes the local repository                    |
| **/**                                    | Displays a pop-up assist panel of line commands |

| **Current Repository – Primary Commands** |                                                                                   |
|-------------------------------------------|-----------------------------------------------------------------------------------|
| **Command**                               | **Description**                                                                   |
| **Add**Dsn                                | Adds dataset or File to ZIGI management                                           |
| **ADDA**ll                                | Adds all Untracked or Modified datasets using Git add                             |
| **Br**anch                                | Changes to, or Creates a new, Branch                                              |
| **Check**                                 | Checks z/OS datasets for updates                                                  |
| **Com**mit                                | Commits updates to Git                                                            |
| **CONvrepo**                              | Converts a non-ZIGI repository to ZIGI compliance                                 |
| **EX**tract                               | Extract delta elements from one, or more, commit levels. Rollback included.       |
| **Find**                                  | Finds string in the table                                                         |
| **Flow**                                  | Displays the ZIGI Flow Menu                                                       |
| **<u>FLOWGO</u>**                         | Creates a new branch based with a clean workspace                                 |
| **<u>FLOWEND</u>**                        | Commits the current Flow and switches to the prior branch                         |
| **<u>FLOWSEL</u>**                        | Selects a different Flow to work on                                               |
| **GiTC**md                                | Git command dialog                                                                |
| <u>**GITH**elp</u>                        | Interactive Git help (man pages)                                                  |
| **GITL**og                                | Displays the Git log                                                              |
| **Gr**ep                                  | Finds strings in Git files                                                        |
| **INFO**                                  | Displays summary information about the repository                                 |
| **Mer**ge                                 | Merges Branches                                                                   |
| **Network**                               | Generates a Network Report                                                        |
| **<u>O</u>**                              | Displays a pop-up assist panel of primary commands                                |
| **Pul**l                                  | Pulls updates from the remote server                                              |
| **Pu**sh                                  | Pushes committed updates to the remote server                                     |
| **REP**laceh                              | Replaces z/OS datasets with Git OMVS files                                        |
| **Rem**ote                                | Adds a remote server to the current repository                                    |
| **S**et                                   | Sets ZIGI defaults                                                                |
| **Sn**apshot                              | Makes a non-Git managed copy of the repository                                    |
| **Sta**sh                                 | Saves the current workspace and restores the latest commit                        |
| **StashL**                                | Lists all Stashes with options to show, drop, and pop                             |
| **St**atus                                | Git Status                                                                        |
| **Tag**                                   | Adds a tag (Git tag) to the current repository                                    |
| **TagList**                               | Lists all active tags with option to create a new branch for a selected tag level |
| **V**iew                                  | Views the repositories OMVS filesystem                                            |

| **Current Repository – Line Selections** |                                                   |
|------------------------------------------|---------------------------------------------------|
| **Command**                              | **Description**                                   |
| **A**                                    | Adds the dataset/file to the Git index            |
| **B**                                    | Browses the dataset/file                          |
| **E**                                    | Edits the dataset/file                            |
| **D**                                    | Shows Git-detected differences (diff)             |
| **H**                                    | Displays commit history (source, commit, recover) |
| **RM**                                   | Removes the dataset/file                          |
| **RN** (or **MV**)                       | Renames the dataset/file                          |
| **U**                                    | Undos an uncommitted change                       |
| **V**                                    | Views the dataset/file                            |
| **/**                                    | Displays a pop-up assist panel of line commands   |

| **PDS Member List - Primary Commands** |                                                      |
|----------------------------------------|------------------------------------------------------|
| **Command**                            | **Description**                                      |
| <u>**ADDA**ll</u>                      | Adds all Untracked or Modified Members using Git add |
| <u>**Com**mit</u>                      | Commits updates to Git                               |
| <u>**GITL**og</u>                      | Views the Git log                                    |
| <u>**Gr**ep</u>                        | Finds strings in Git file                            |
| <u>**L**ocate</u>                      | Locates a member in the table                        |
| **<u>O</u>**                           | Displays a pop-up assist panel of primary commands   |
| <u>**Re**set</u>                       | Resets the ISPF Statistics Userid                    |
| <u>**So**rt</u>                        | Sorts the columns                                    |
| <u>**St**atus</u>                      | Git status                                           |

| **PDS Member List – Line Selections** |                                                     |
|---------------------------------------|-----------------------------------------------------|
| **Command**                           | **Description**                                     |
| **S**                                 | Edits the member                                    |
| **A**                                 | Adds the updated member to Git index                |
| **AB**                                | Adds the member as a binary member to the Git index |
| **D**                                 | Shows Git-detected differences (diff)               |
| **H**                                 | Displays commit history (source, commit, recover)   |
| **RM**                                | Removes the dataset/file                            |
| **RN** (or **MV**)                    | Renames the dataset/file                            |
| **U**                                 | Undoes an uncommitted change                        |
| **/**                                 | Displays a pop-up assist panel of line commands     |

| **ADDDSN – Primary Commands and Line Selections** |                                                                  |
|---------------------------------------------------|------------------------------------------------------------------|
| **Command**                                       | **Description**                                                  |
| **F**ind                                          | Finds a string in the dataset name                               |
| **A** and **S**                                   | Adds the selected dataset to ZIGI management as a text dataset   |
| **AB**                                            | Adds the selected dataset to ZIGI management as a binary dataset |
| **B**                                             | Browses the selected dataset                                     |

| **Commit -Primary Commands and Line Selections** |                                                                                    |
|--------------------------------------------------|------------------------------------------------------------------------------------|
| **Command**                                      | **Description**                                                                    |
| <u>**Im**port</u>                                | Imports the commit text from a dataset (import dsn or import blank to be prompted) |
| **I \#**                                         | Insert \# rows                                                                     |
| **Line Selection**                               |                                                                                    |
| **I** or **I\#**                                 | Insert rows                                                                        |
| **D** or **D\#**                                 | Delete rows                                                                        |

| **EXtract and TagList Commands and Line Selections** |                                                                                       |
|------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Command**                                          | **Description**                                                                       |
| **<u>Only</u>**                                      | Limits the display to rows with the provided string                                   |
| **<u>Refresh</u>**                                   | Rebuilds the display with all entries                                                 |
| **<u>S</u>**                                         | Shows the commit or tag details                                                       |
| **<u>C (Taglist)</u>**                               | Creates a new branch from the selected commit or tag level.                           |
| **<u>X</u>**                                         | Extract changed elements to non-Git files for packaging from all selected Commit/Tags |

| **History - Line Selections** |                                                 |
|-------------------------------|-------------------------------------------------|
| **Command**                   | **Description**                                 |
| **<u>S</u>**                  | Views historical source                         |
| **<u>C</u>**                  | Views Commit information (log)                  |
| **<u>R</u>**                  | Recovers the source from that Commit level      |
| **<u>/</u>**                  | Displays a pop-up assist panel of line commands |

| **Stash List – Command and Line Options** |                                           |
|-------------------------------------------|-------------------------------------------|
| **Command**                               | **Description**                           |
| **<u>CLEAR</u>**                          | Commands to clear all stashes             |
| **<u>B</u>**                              | Creates a new Branch from the stash       |
| **<u>D</u>**                              | Shows the stash summary and Diffs         |
| **<u>P</u>**                              | Pops the stash into the current workspace |
| **<u>R</u>**                              | Removes (drop) the selected stash         |
| **<u>S</u>**                              | Shows the stash summary                   |

| **ZG – Command and Options**                      |                                                                          |
|---------------------------------------------------|--------------------------------------------------------------------------|
| **Command**                                       | **Description**                                                          |
| **<u>ZG</u>**                                     | Command line interface to ZIGI                                           |
| **Syntax: ZG dataset(member) \[blank,A,AC,ACP\]** |                                                                          |
| **Blank**                                         | Pop-up prompt for options                                                |
| **<u>A</u>**                                      | Performs a Git Add for the member and copies it into the OMVS filesystem |
| **<u>AC</u>**                                     | Git Add plus performs a Git Commit                                       |
| **<u>ACP</u>**                                    | Git Add, Commit, and Push                                                |
