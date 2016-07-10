## Introduction
[Git][Git Link] is a simple version control system (VCS) that is widely used for software projects around the world. 
[GitHub][GitHub Link] and [BitBucket][BitBucket Link] both offer convenient hosting services for projects that use Git for version control. GitHub is by far the most popular hosting service, with over 14 million users and major projects like `Linux` (cf. BitBucket has approximately 3 million users). Both services offer similar features but GitHub tends to be used more for public and open source projects. It is important to note that Git is a *tool* for managing source code and GitHub and BitBucket are a *services* for hosting projects that use Git for version control. 

## Version Control 
Version Control Systems track changes made to a file (or set of files) over time so that it is possible to recall specific versions later. This is useful for software project as it allows one to revert files (or entire projects) back to a previous state and/or compare changes over time and/or find bugs. 

#### Local VCS:
One common (and by far the most simple) VCS method is to copy files into another directory. The downside to this approach is that it is easy to make mistakes and accidentally write to the wrong file or copy incorrect files over. To deal with this, programmers developed *local* VCSs that maintained a simple database which tracked all the changes made to files:

<p align="center">
  <img src="https://git-scm.com/book/en/v2/book/01-introduction/images/local.png" alt="Git VCS" width="500">
</p>

#### Centralized VCS:
The local approach is problematic because the entire history of the project resides in a single place, and there is a risk of losing the entire project (e.g. due to disk failure). It also makes it difficult to collaborate with other developers to develop software together. To deal with this, programmers developed *centralized* VCSs which have a single server that stores all the versioned files and a number of clients *check out* files from the central repository. This approach allows multiple developers to work on the same project and gives administrators solid control over user access (i.e. who does what) - but it still has a *single* point of failure. This means if the central server fails, it is possible to lose the entire history of the project except single snapshots developers happen to have kept on their local machines. 

<p align="center">
  <img src="https://git-scm.com/book/en/v2/book/01-introduction/images/centralized.png" alt="Cent VCS" width="500">
</p>

#### Distributed VCS:
We have seen that both the *local* and *centralized* VCSs suffer from having a single point of failure. To overcome this, programmers developed *distributed* VCSs, in which clients don't simply *check out* the latest snapshot of the files, but *clone* the entire repository - which is essentially a full backup of all the data. This means that any of the client repositories can be copied back up to the server for a full restoration in the event of a server failure. Moreover, DVCSs can handle several remote repositories to enable simultaneous collaboration. 

<p align="center">
  <img src="https://git-scm.com/book/en/v2/book/01-introduction/images/distributed.png" alt="Trad VCS" width="600">
</p>

## Key Idea: Snapshots
Most VCS store track changes made to each file over time and stores information as a list of file-based changes:

<p align="center">
  <img src="https://git-scm.com/book/en/v2/book/01-introduction/images/deltas.png" alt="Trad VCS" width="600">
</p>

Git, on the other hand, regards data as a stream of *snapshots* of a file system. Each time the state of a project is saved, a *snapshot* of the files and a reference to the snapshot is stored:

<p align="center">
  <img src="https://git-scm.com/book/en/v2/book/01-introduction/images/snapshots.png" alt="Git VCS" width="600">
</p>

## States
Git has three main *states* that files can reside in:
- **Committed**: Data has been safely stored in the local Git database.
- **Modified**: Changes have been made to the file, but haven't been committed yet.
- **Staged**: Modified files have been marked to be committed.

This leads to the three main *sections* of a Git project:
- **`.git` directory**: Where Git stores the metadata and object database for your project. This is what is copied when you *clone* a repository from another machine.
- **Working Directory**: Single *checkout* version of your project. These files are *pulled* out of the compressed database in the `.git` directory and placed on disk for use.
- **Staging Area**: File that stores information about what will be committed next.

[[https://git-scm.com/book/en/v2/book/01-introduction/images/areas.png|alt="Git States"|width=700px]]

The basic Git workflow is as follows:
1. Modify files in working directory.
2. Stage the files, adding snapshots of the files to the staging area.
3. Commit the files in the staging area to store them permanently in the `.git` directory.

## Getting Started
To get started with Git and GitHub, please refer to [GitHub Help][Git Help Link]. 
For those who intend to use the command line interface, your typical workflow is likely to involve the following commands:
```{markdown}
## Pull changes from the server.
git pull origin master

## After making changes, inspect the status of the working tree.
git status

## Update the index using the current content found in the working tree.
git add . 

## Record changes to the repository.
git commit -am "Added feature X for purpose Y"

## Pull changes again in case changes have been made on the server.
git pull origin master 

## Update remote server.
git push origin master 
```

Note: Those who want an in-depth introduction to Git would seem well advised to consult the [Pro Git][Git Book Link]
book. Those who want a quick cookbook-style guide to get started would profit from reading [Git - No Deep Shit][Shit Link].

[Git Link]: https://git-scm.com/
[GitHub Link]: https://github.com
[BitBucket Link]: https://bitbucket.org/
[Git Book Link]: https://git-scm.com/book/en/v2/
[Git Help Link]: https://help.github.com/articles/set-up-git/
[Shit Link]: http://rogerdudler.github.io/git-guide/