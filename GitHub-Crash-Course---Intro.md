# Intro

This will be a quick intro into how to use Git and Github. Every company I've worked for has set up their projects pretty similarly to this, so if you learn a little bit of this you'll be in a pretty good position moving forward. Another thing to remember is that Github is just a tool and the benefit that it brings really comes down to how much our team is able and willing to put into using it; so if anything is too extra or complicated we can switch things up and make it more straight forward - as always communication is key!

I'm going to be structuring this document as how to use our repo specifically, but the concepts are really transferable to any open source project you'll work on in the future. 

# Terminology / Concepts

[Version/Source Control](https://en.wikipedia.org/wiki/Version_control)

[Git](https://git-scm.com/) - Source control software

[Github](https://github.com/) - Hosting service for git repositories

[Commit](https://www.gitkraken.com/learn/git/commit) - A commit is a snapshot of your code at a specific point in time

Something important to note, that gets confused often, is the difference between Git and Github. Git is the source control back-end that powers Git repositories. It's what gives us the ability to make, create, and update repos. Github is only a hosting service for Git repos. You can think about Github as being the UI front-end for Git repos, and while there is a lot of functionality that you can accomplish on your repos via github, Github is not the actual version control, and is separate from git.

# Tools
[VSCode](https://code.visualstudio.com/)

I like to use VSCode, the source control extensions it has are really nice, but honestly everything can be done via your preferred terminal/text editor combination.

# Set up
While it's not required for you to have a Github account to download the files from our repo, it'll be necessary for us to communicate on issues together, and push changes back to the repo, so your very first step should be to [create an account](https://github.com/join)

Once you have an account set up you'll need to download the files to your local machine. As I said earlier I'll be demonstrating everything in VSCode but the concepts are pretty broad and you should be able to do everything in your favorite text editor or IDE.

## Downloading the files to your local machine
Open a new terminal window within VSCode

![](https://i.imgur.com/VQjQyJv.png)

cd into the directory that you'll want your local files to live

![](https://i.imgur.com/hbPutZJ.png)

Use the following command to [clone](https://git-scm.com/docs/git-clone) the repo files onto your local machine: `git clone https://github.com/wethegreenpeople/CPE301GroupProject`

Now that the files are on your machine, open the folder within VSCode, and you'll be ready to start programming!

![](https://i.imgur.com/gnG0afE.png)

# Programming

## Branching
Branching is a key component to open source and working on projects with other team members. It allows us to separate the code that we are working on from interfering with code that other people are working on. It also allows us to upload code that might not be fully functional yet, but we want to track/not lose, or just to be able to upload a piece of code and have it reviewed by other team members.

A good habit for any project you work on is to _never_ upload code/commit changes to the main branch. The main branch is reserved for code that has been reviewed, and is at a state that is (hopefully) bug free. It doesn't necessarily have to be code that is ready to be shared with Dr. Lancaster, but it shouldn't be a mess.

You're free to create branches to your hearts content, and the code in your branch can be the wild wild west. If you're working on a team they'll typically have rules about branch names and other specifics but in our case I think we'll be fine doing whatever.

So that being said, lets go ahead and switch our branch in VSCode to our development branch. If you look in the bottom left of VScode you'll see we're currently in the main branch, if you click on that you can switch to the dev branch.

![](https://i.imgur.com/qCFO6ak.png)

![](https://i.imgur.com/FfIOc7t.png)

Now that we're in our dev branch we can be confident to work on code without altering / messing up code that as a team we've agreed is in an "okay" state.

## Making Changes
At this point, the programming aspect is very straight forward, and not really much different than anything else you would do. If you want to work in the Arduino IDE and simply move the files over to the folder that we cloned earlier, you can do that. For me personally I like to work entirely inside VSCode using the [Arduino Extension](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.vscode-arduino).

So lets start making some changes!

The first thing I want to do is update our README file to include a link to our Wiki, for easy access. After I add the line I want, and save the file, you'll notice that the file explorer shows that a file has been modified.

![](https://i.imgur.com/SkS0mRw.png)

Any time you update a file, or create a new file, the file explorer will let you know that the file is different than what currently exists on the repo. This means that _only you_ have access to those changes.

Since we've made a change, lets go ahead and commit our change.

### Committing Changes
A commit is simply a snapshot of our code. When we commit our code, we add a commit comment that lets other people know what changes happened in this commit. **A good habit is to make sure that your commits are small, and the changes are are related.**. This is not super necessary and people break this rule all the time, but it's super helpful when people follow it.

So lets go ahead and switch over to our source control tab

![](https://i.imgur.com/ZPrlvpY.png)

The source control tab will show all of the changes that have happened to all of the files, since the last time you added a commit. In this case, I've only changed one file, so that's all the changes that I see here.

If I click on the file I'll see a [diff](https://en.wikipedia.org/wiki/Diff). A diff is just a comparison of the changes that you made to a file, and what was previously there. It'll show you lines that you've added, and lines that you've removed.

Because I've only added a line, the line that I've added is highlighted in green on the right hand side to indicate that is the addition to the file.

![](https://i.imgur.com/G9J0VQf.png)

**Good habit tip:** always review your files before committing your files. It's always a good idea to check that you're not committing files that you don't actually need, or that a change that maybe you intended only as a temporary fix for something doesn't get persisted to the repo.

Now we're going to add a descriptive message to about our change (Dr. Lancaster specifically said we need to have descriptive commit messages so we need to make sure that we are doing that), and commit our changes.

![](https://i.imgur.com/Aev75Ac.png)

You can now click on the checkmark, to commit the changes. Once you commit the changes you might get a message about not having any staged files, you can just go ahead and click the button that says you want to stage all the changes and commit directly. You can read more about [staging here](https://githowto.com/staging_and_committing), it's not something that you'll typically need to do. 

## Pushing and pulling
Now that your changes are committed you have a snapshot of your code at this specific point in time. You can have multiple commits, that all represent different states of your code. These all still live locally on your machine, and are still not shared with the rest of the team. 

So, the next step is pushing your changes, this means that you're taking any/all of the commits that are on your local machine and pushing them to the shared repo.

This step is pretty simple, if you click on the three dots, you'll see a "Push" option in the drop down menu

![](https://i.imgur.com/1CwTQTO.png)

And now the changes live on Github, where any of the team members are able to look at, and review the code/changes

The opposite of pushing, is pulling. This means that you are taking all of the code that currently lives on the shared repo, and are downloading them onto your local machine. 

**Good habit tip:** Always pull changes before you start working on code, this ensures that any bug fixes, changes, updates, live in your local files before you start making changes.

## Pull requests

Our change currently lives only in the dev branch. This means that any changes we've made in dev branch are not on the main branch. So how do we get our changes on the main branch? We need to create what's called a [pull request](https://www.gitkraken.com/learn/git/tutorials/what-is-a-pull-request-in-git).

Pull requests are simply a way for us to say "Hey, we've made some changes on this specific branch that we think are complete, and ready to be a part of the main branch".

**Note:** A pull request _is not_ pulling changes. Pulling changes downloads files to your local machine, a pull request means that you're asking for changes to be merged into a different branch.

**Note:** We don't have to do this for this project if you don't want. It's something that's standard when you're working for a company, but we don't have any hard rules set on our branches. If we just commit to the main branch, or just commit solely to the dev branch it'll all work the same. I'll make sure that the changes end up where they need to end up, no problem.

Using the Github VSCode extension (that comes installed default now? Not sure about this one) you'll be able to click the pull icon, and create a new pull request

![](https://i.imgur.com/7bGiS9p.png)

This step is pretty straight forward, you don't even need to add a description if you don't want - you'll be able to see all of the commits and the included messages after a pull request is made

![](https://i.imgur.com/D17TADU.png)

![](https://i.imgur.com/ykFGq0f.png)

At this point any one of us will be able to review the changes, and merge them into the main branch.

# Project management

Issues are a good way to let other people know what needs to be worked on in our project. We can use it to track small bugs that need to be fixed, or whole features that need to be added to the project. This enables us to not step on each others toes by working on the same issue, and also gives us a visual of what needs to be done.

Lets go ahead and create a simple issue

Within the github extension on VSCode, we can create a new issue

![](https://i.imgur.com/U1wb940.png)

![](https://i.imgur.com/BUVgNId.png)

You can also look at, create, and assign yourself to issues on the [github issue page](https://github.com/wethegreenpeople/CPE301GroupProject/issues). Which is typically my preferred method, as the Github interface is a little sleeker for this sort of stuff.

Again, no hard rules for this part, but I think it would be nice if we just created issues as we thought of things that need to be implemented and worked on it from there. If we assign ourselves it might be nice to make sure that we're not overlapping on work - but that's something we can discuss together.
