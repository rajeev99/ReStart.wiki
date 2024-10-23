## Git Commands

Git is a version control system that allows you to track changes in your codebase. Here are some commonly used Git commands:

- `git init`: Initializes a new Git repository.
- `git add <file>`: Adds a file to the staging area.
- `git commit -m "<message>"`: Creates a new commit with a descriptive message.
- `git status`: Shows the current status of the repository.
- `git branch`: Lists all branches in the repository.
- `git checkout <branch>`: Switches to a different branch.
- `git merge <branch>`: Merges changes from a different branch into the current branch.
- `git push`: Pushes local commits to a remote repository.
- `git pull`: Fetches and merges changes from a remote repository.
- `git log`: Displays a log of all commits.
- `git clone <project url>`: Downloads a project with the entire history from the remote repository.
- `git diff [file]`: Shows changes between the working directory and the staging area.
- `git diff --staged [file]`: Shows any changes between the staging area and the repository.
- `git branch [-a]`: Lists all local branches in the repository. With -a option, it shows all branches (including remote branches).
- `git branch [branch_name]`: Creates a new branch, referencing the current HEAD.
- `git rebase [branch_name]`: Applies commits of the current working branch and applies them to the HEAD of [branch] to make the history of your branch more linear.
- `git checkout [-b] [branch_name]`: Switches the working directory to the specified branch. With -b option, Git will create the specified branch if it does not exist.
- `git push --set-upstream origin <branch_name>`: Pushes a new branch to Github for the first time.

These are just a few examples of Git commands. There are many more commands and options available to manage your codebase effectively using Git.