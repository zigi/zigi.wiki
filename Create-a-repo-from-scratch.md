# Warning: Outdated. Needs updated


## Creating a new repository
In the zigi main panel execute the command "create" and enter the name of your repo and the 'USS_path' where you want to store it.
![Screenshot from 2019-10-22 23-24-24](https://user-images.githubusercontent.com/117615/67334986-4e6df400-f523-11e9-92f2-5f11ebea24a3.png)

Zigi will then create that local repository, add a .gitattributes file (to take care of ebcdic/ascii conversions) and do a first commit in your new repository.

## Working with your new repository
From the main panel select your new repository.
![Screenshot from 2019-10-22 23-28-46](https://user-images.githubusercontent.com/117615/67335453-026f7f00-f524-11e9-8846-4ef7c29f4d99.png)

You will then see your brand new repository.
![Screenshot from 2019-10-22 23-31-47](https://user-images.githubusercontent.com/117615/67335537-24690180-f524-11e9-84bb-9ea89a65b56d.png)

## Adding z/OS datasets to your repository
By using the "ADD" command you can add a PDS (or a flat-file) to your repository
![Screenshot from 2019-10-22 23-33-57](https://user-images.githubusercontent.com/117615/67335695-727e0500-f524-11e9-9c15-22881195fabc.png)

Press enter and you'll see this PDS as 'untracked' in your repository.
![Screenshot from 2019-10-22 23-34-33](https://user-images.githubusercontent.com/117615/67335731-86c20200-f524-11e9-9a7f-09f04ecb2a9a.png)

## Adding to index
You can then add the full PDS to the index (by typing an A in front of it). Or add individual members by first selecting the PDS with the S option, then add the members you like via the A command in the next panel.
![Screenshot from 2019-10-22 23-37-22](https://user-images.githubusercontent.com/117615/67336021-ef10e380-f524-11e9-90bb-07fd1977f4a8.png)

## Getting the full status
By typing STATUS on the command line you can see the current status of the repository
![Screenshot from 2019-10-22 23-38-44](https://user-images.githubusercontent.com/117615/67336141-1d8ebe80-f525-11e9-950d-59938a533950.png)

## Commit
To commit your code, type COMMIT on the command line. Then give a (descriptive) commit-message
![Screenshot from 2019-10-22 23-39-30](https://user-images.githubusercontent.com/117615/67336197-38f9c980-f525-11e9-9cf1-4db360976412.png)

## Log
Then type GITLOG at the command line to see the output of git log
![Screenshot from 2019-10-22 23-40-54](https://user-images.githubusercontent.com/117615/67336324-6e061c00-f525-11e9-97bb-0a3a4701f917.png)
