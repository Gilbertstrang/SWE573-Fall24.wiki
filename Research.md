This page is about what has been researched for the project.

[**1.** Git](https://github.com/Gilbertstrang/SWE573-Fall24/wiki/Research#git)

[**2.** Wikidata](https://github.com/Gilbertstrang/SWE573-Fall24/wiki/Research#wikidata)

## Git

Git is a distributed version control system that tracks versions of your code. It was created to be used for Linux kernel development by Linus Torvalds.

Git's structure is an acyclic directed graph. Each commit is a node in the graph, and branches and tags are pointers to nodes.

[Relevant video for learning git](https://youtu.be/1ffBJ4sVUb4?si=et1sJwg4ePmOs8EN)

### Some useful git commands

**git config**

`git config --global user.name "<firstname lastname>”`

Command for configuring user information. Name can also be e-mail.

**git init**

`git init`

Command for initializing a git directory.

**git clone**

`git clone <url>`

Command for retrieving a remote repo from URL.

**git status**

`git status`

Command for showing modified files in the current directory.

**git add**

`git add <file>`

Command for adding a file to next commit stage.

**git reset**

`git reset <file>`

Command for removing a file from commit stage.

**git commit**

`git commit -m "<message>"`

Command for committing staged files as a new snapshot.

**git branch**

`git branch <branch name>`

Command for creating a new branch at the current commit. Without <branch name> this lists all your branches.

**git checkout**

`git checkout`

Command for switching to another branch and check it out into the working directory.

**git merge**

`git merge <branch>`

Command for merging specified branch's history into the current branch.

**git log**

`git log`

Command for showing all commit history in current branch.

**git push**

`git push <alias> <branch>`

Command for sending local commits to the remote repo.

**git pull**

`git pull`

Command for fetching and merging any commits from the remote branch.
## Wikidata

Wikidata is a free, collaborative, multilingual, secondary database project that collects organized information to support Wikipedia, Wikimedia Commons, other wikis in the Wikimedia movement, and beyond.

It uses **Markdown** for its syntax.

