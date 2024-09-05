## Version Control

Version control is a system that manages changes to source code over time. It allows multiple people to collaborate on a project, track and revert changes, and maintain a history of modifications. Version control systems (VCS) can be centralized or distributed.

## Git

**Git** is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on a project simultaneously without interfering with each other’s changes. Key features of Git include:

- **Branching and Merging**: Git allows for the creation of branches, which are separate lines of development. You can merge branches to integrate changes.
- **Commit History**: Git records changes in a repository with a history of commits, each associated with a unique ID and metadata.
- **Distributed Nature**: Every developer has a full copy of the repository, including its history, enabling offline work and resilience against data loss.
- **Staging Area**: Git includes a staging area where changes can be reviewed before committing them to the repository.

## GitHub

**GitHub** is a cloud-based hosting service for Git repositories. It provides a web-based graphical interface, along with access control, collaboration features, and issue tracking. Key features of GitHub include:

- **Repositories**: GitHub hosts Git repositories, making them accessible over the internet.
- **Pull Requests**: A feature that allows developers to propose changes and review code before merging it into the main branch.
- **Issues and Projects**: Tools for tracking bugs, tasks, and project management.
- **Actions**: GitHub Actions for automating workflows, such as testing and deployment.
- **Collaboration**: Support for collaborative coding with features like forks, branches, and collaborative pull requests.

## TFVC (Team Foundation Version Control)

**TFVC** is a centralized version control system provided by Microsoft as part of Azure DevOps Services (formerly known as Team Foundation Server, TFS). Unlike Git, which is distributed, TFVC is centralized. Key features of TFVC include:

- **Centralized Repository**: All version control data is stored on a central server, and users check out files for editing.
- **Branching and Merging**: TFVC supports branching and merging but handles these differently compared to Git.
- **Check-ins and Shelving**: TFVC allows developers to check in changes to the central repository and to shelve changes for later use.

## Summary

- **Git**: A distributed version control system that tracks changes and allows multiple developers to work on a project simultaneously.
- **GitHub**: A web-based platform that hosts Git repositories and provides tools for collaboration, issue tracking, and project management.
- **TFVC**: A centralized version control system from Microsoft used for tracking changes to files in a single, central repository.

## Git Commands: Working with Local Repositories

• **git init**
The command git init is used to create an empty Git repository. After the git init command is used, a .git folder is created in the directory with some subdirectories. Once the repository is initialized, the process of creating other files begins.

• **git add**
Add command is used after checking the status of the files, to add those files to the staging area.
 Before running the commit command, "git add" is used to add any new or modified files.

• **git commit**
The commit command makes sure that the changes are saved to the local repository. The command "git commit –m <message>" allows you to describe everyone and help them understand what has happened.

• **git status**
The git status command tells the current state of the repository.
 The command provides the current working branch. If the files are in the staging area, but not committed, it will be shown by the git status. Also, if there are no changes, it will show the message no changes to commit, working directory clean.

• **git config**
The git config command is used initially to configure the [user.name](http://user.name/)  and user.email. This specifies what email id and username will be used from a local repository.
 When git config is used with --global flag, it writes the settings to all repositories on the computer.

Git Commands: Working with Remote Repositories
• **git remote**
The git remote command is used to create, view, and delete connections to other repositories. The connections here are not like direct links into other repositories, but as bookmarks that serve as convenient names to be used as a reference.

• **git clone**
The git clone command is used to create a local working copy of an existing remote repository. The command downloads the remote repository to the computer. It is equivalent to the Git init command when working with a remote repository.

• **git pull**
The git pull command is used to fetch and merge changes from the remote repository to the local repository. The command "git pull origin master" copies all the files from the master branch of the remote repository to the local repository.

• **git push**
The command git push is used to transfer the commits or pushing the content from the local repository to the remote repository. The command is used after a local repository has been modified, and the modifications are to be shared with the remote team members.

• **git log**
The git log command shows the order of the commit history for a repository.
 The command helps in understanding the state of the current branch by showing the commits that lead to this state.