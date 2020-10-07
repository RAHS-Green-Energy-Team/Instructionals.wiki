This information comes curtesy of the RAHS Robotics team. For this reason, the examples are given in the contest of programming a robot. The information can still be applicable to us, and is extremely pertinent to 'real-world' programming.

### What is Git?
Git is a tool used by programmers for version control purposes. It allows us to track changes we have made over time and make sure that with each new version of code we are improving on our project rather than introducing new bugs (as much as possible).

All of this information comes form the sources linked at the bottom of the page, but if you are confused start with that first link. That will redirect to [docs.wpilib.org](docs.wpilib.org) which is your programming bible, as I have said before.

### Important Vocabulary
* **Repository**: the data structure of your code, including a .git folder in the root directory
* **Commit**: a particular saved state of the repository, this includes all files and additions
* **Branch**: a means of separating various commits, having a unique history. This is primarily used for separating development and stable branches
* **Push**: update the remote repository with your local changes
* **Pull**: update your local repository with the remote changes
* **Clone**: retrieving a local copy of a repository to modify
* **tag**: marking a working version of code to easily refer back to it in the future
* **Merge**: combining various changes from different branches/commits/forks into a single history

### How does this work?
On Phoenix Force we start by creating a **repository** for this season's robot code, usually named something like '2020InfiniteRecharge).

Each programmer will **clone** this remote (on the internet) repository locally on their computers (downloaded offline).

That repository will have a default **branch** named 'Master' no edits should be made on this branch, finalized code should be **pushed** to this branch only when its triple-confirmed to be bug free. If and when we reach a version of code that works smoothly overall, would be acceptable for driving the robot, and that is an improvement on previous versions, we **tag** that version on this branch. ex: v1.0.0

The working **branch** is called 'dev' (short for developing), this branch is the most recent compilation of all of the different project people have been working on. It is not as strict as the 'Master' branch, if the code for a feature has been finished and seems to be working ok it should be **pushed** to dev.

Every time we begin developing a new feature, we will create a new **branch** for that feature. This can be anything from drive base, to vision, to autonomous etc. Individuals she do initial work and testing on their own isolated branch and **merge** them into dev once there is a working model in effect. (NOTE: the difference between **merge** and **push**. Merge should be used if the old branch is no longer needed, push should be used if you are copying code from one branch to another and would like to continue working on both branches separately).

**This is modeled in the flow chart below:**
![](https://docs.craftercms.org/en/3.0/_images/feature-dev-gitflow.png)


### How do I do this?
All of the changed we're talking about unless otherwise stated happen through command line. Make sure Git is installed on your computer (check out the Wiki on Git!), and use the following commands in the command line to make changes.

Commit:
`git add *` [Enter]
`git commit -m "Adds a description to the repository"`
`git push`

Pull:
`git pull origin [branchname]`

Push:
`git push`

Create a branch:
`git branch [branch name]`

Enter/Select Branch:
`git checkout [branchname]`

### Best Practices
It is important for a programmer to always **pull** code downstream from dev every time you begin work on a project and **commit** any changes that are made during that time. This should be done certainly every working day, if not several times throughout the session. You should also always **push** your work to the cloud every so often so that there is a remote backup of your work, it will not autosave for you.

It is also helpful for others if you state your changes when naming your **commits**. ex: "Tuned PID on drivebase. Changed constants as motor ports were rewired". This allows us to see what version of code we are looking at if we need to backtrack through old versions.

Something we don't make use of enough is the pull request function. When your isolated code for a specific feature on the robot has reached a point where it is ready to be **merged** into the base project, you can open a pull request which allows others to review your changes. This eliminates the need for "Hey [insert lead's name], can you come look at this before I push it to dev?". Make your changes, **commit** them, and **push** them. Navigate to the head branch on GitHub.com and click on the pull request tab at the top of the screen. Click the 'New Pull Request' button, select the branch you edited and the branch you want to merge it into and select 'Create Pull Request'. Now, your team mates and leads can look at the merge request and make sure it won't cause issues with code that has already been written.

### Why is this important?
This method allows us to trace when a bug may have been introduced. It allows us to backtrack to older versions of code if we get stuck. Multiple people can edit the same code without making changes that conflict. It allows us to organize our work etc. etc.

### Other Features
Github.com has other features that we don't use much but that can help with workflow over all. the Wiki feature is an example of this. Other features include Issues, Projects, and Teams.

Issues are a way of suggesting changes be made or reporting bugs in code. This is often used for high profile organizations (think Microsoft) for users to report bugs to developers or ask for new features using GitHub.

Projects are GutHub's knock-off of Trello.com. They exist within an organization or a repository and have columns with topic cards to organize workflow. Usually there is a To-Do column, a In Progress column, and a Done column and developers can move cards through the columns so others can see where they are at with their tasks.

Teams are made up of members of an organization and can include collaborators from outside the organization as well. This feature is mostly used for communication and looks a lot like Discord or Slack.

### Resources
[https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html](https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html)
[https://guides.github.com/activities/hello-world/#pr](https://guides.github.com/activities/hello-world/#pr)
[https://yangsu.github.io/pull-request-tutorial/](https://yangsu.github.io/pull-request-tutorial/)
[https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
