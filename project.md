# Welcome to the swe-573-fall-2021 wiki!

This wiki will be weekly updated with the information of corresponding changes.

## Topics of the 1st Week 
* Research of Git 
* Research of Wikidata 
* Creating the project infrastructure of our term project

Elaborate notes regarding the topics above are as follows.

### Research of Git

Git is a version control system (VCS) that provides a complete data regarding the history of a file or a file set. A version of a file means that the content of a file or a file set at any specific time, which was signed by a commit object. We can easily view or recall these versions via these commit objects. In addition, as each commit object stores the information of its previous commit object, the difference between the version we observe and its previous version can be viewed. Commit objects have IDs, which are unique strings among each other. They also contain the branch information. When we merge two branches each other, a new commit object that we call "**merge commit**" is created on the base branch. The last commit object of a branch keep a reference called `HEAD`, which sometimes simplify to return the last stabil version of a branch from the `staging area`.

Now, it's time to tell about the `staging area`. Staging area in Git is a draft space, in which we prepare the next version of a file or a file set. We can check the status of the staging area via the command `git status` that presents us which files were modified, deleted, created. It gives an idea to us about whether the status of the staging area is relevant to create new commit object.

Via Git, we can simply collaborate with others. Setting a shared Git repository as remote repository, we can both pull commits from and push commits to this repository with others. The remote repository may be considered as a common pool of a team.

### Research of Wikidata
