Git - program that help to perform version control of our pipeline if more then one person work on its improvement. 

* How to install Git on your computer: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
* Git identification: 
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
$ git config --list (checking your settings)
```
* Getting help of any Git command:
```
$ git help <verb>
$ git <verb> --help
```

## Main commands
* Clone the repository (once you cloned the repository, you don't need to do it again)
```
$ git clone https://github.com/aibliznina/goryanin_unit
```
Now you have repository `./goryanin_unit` on your local computer and a branch called **master**, where you can see commits and pipeline changes that were done by another people, who has access to this repository. 

* Checking the status of files on your local computer:
```
$ git status
```
This command will show if you have changes of pipeline on your local computer that were not committed, on which branch you are now and if your branch has older version compared with repository:
```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
```
* Viewing the commit history:
```
$ git log
```
This command will show you commits that were done by another people:
```
$ git log
commit ca82a6dff817ec66f44342007202690a93763949
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Mon Mar 17 21:52:11 2008 -0700

    changed the version number

commit 085bb3bcb608e1e8451d4b2432f8ecbe6306e7e7
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Sat Mar 15 16:40:33 2008 -0700

    removed unnecessary test

commit a11bef06a3f659402fe7563abf99ad00de2209e6
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Sat Mar 15 10:31:28 2008 -0700

    first commit
```
* Bringing your branch **master** up to date:
```
$ git pull origin master
```
After that you will have new version of `./goryanin_unit` repository on your local computer. 
* If you did some pipeline changes on your local computer, you need to push it to GitHub repository, so everybody can see it. You need to do:
```
$ git add (Adding pipeline changes that you done on your local computer:)
$ git commit -m "Write here what you have done" (Commit your changes)
$ git push (Send your changes to GitHub repository)
```
Now everybody can see your commit and changes in Commit History. 
* You can create new folder in this repository:
```
$ cd ./goryanin_unit
$ mkdir new_folder (after that you can add some files to this folder)
$ git add new_folder
$ git commit -m 'Add new_folder'
$ git push
```