If you're working on a hack using any variant of decomp (such as HackerSM64), you'd be stupid not to use Git. But a lot of confusion arises around the tool, so let's clear it up with a guide! Here you'll learn just what Git is, and work around many of its most common features.

## What is Git?

[Git](https://git-scm.com/), in a nutshell, is a tool to store the history of your work on a software project. You add changes in the form of "commits" to the "repository", and can go back to any version of your project at any time!

> "...It's like Google Docs, but for coding"

Now you might be wondering, "Google Docs has **collaboration** between any number of people. Does that mean Git does too?"

And the answer to that is, yes! Git can be used to collaborate with people all over the world for your project.

## What about GitHub?

GitHub is a website where you can host a git repository for others to download and make changes to. From there, they can make a "Pull Request" to your repository, and you (and potentially a team of reviewers) can choose whether you want that change merged in. 

Collaboration on a small scale through a private GitHub repo is the gold standard around the community, but some users prefer other hosting services like GitLab and BitBucket, since they're able to be self-hosted.

## How can I get started?

You already did! When downloading HackerSM64 for the first time, you ran this command:
```
git clone https://github.com/HackerN64/HackerSM64.git
```
This downloads all of the code repository's files, as well as its history as a Git repo. Run:
```
git log
```
to see what has changed since you cloned. (and press `q` to quit that menu)

---
## Lesson 1: Set up your Git name and email

If you want to commit a change to your repository, you'll have to tell Git who you are, so it can append your name to the commits you write. This makes it easy to see who changed what in a repo.

```
git config --global user.name "your name"
git config --global user.email "your email"
```
The email/name you use doesn't have to be your real name/email address, if you're worried about that. It's just to mark who made changes and, in a public repository like the Linux kernel, who to email regarding the change.

[See it in action!](https://asciinema.org/a/a0XBzfui8hhSw6lYloUM1kqzl)

---
## Lesson 2: Making a branch

First you might be asking, "What's a branch?" After this tutorial, you'll know all about how they're the best thing to happen to your workflow since sliced bread!

```
git checkout -b my_new_branch
```

the `-b` flag creates a brand new branch called `my_new_branch`, and `git checkout` switches you to that branch. If you look at the asciinema videos I have under each lesson, you'll see that I will also run `git status`. This is a super useful command that lets you see what branch you're on, as well as any files you've changed that are ready to commit.

[See it in action!](https://asciinema.org/a/NvJfB1AyKcr5PwYTKfQcDMNFJ)

---
## Lesson 3: Making changes and Committing them to your new branch

Now that you're on a new branch, let's make some changes!
1. Open up your [text editor](https://romhacking.com/forum/6065b1f5075b4d10db28da58/6065b482075b4d10db28da66/606b4d723b1fd40ccc8e6c37) and make a change to some random file. Maybe you want to change some text, or do a debug print somewhere.
2. After that change is made, commit it using
```
git add --all

git commit -m "short description of what you changed"
```

(Note: I fumble around the file I decided to change a lot before finding the thing I wanted to change lol)

[See it in action!](https://asciinema.org/a/nk8ECWvLhoXvhTMbwnAd4UIOz)

---
## Lesson 4: Make another change on another branch

After your change is committed, run
```
git checkout master

git checkout -b my_new_branch_2
```

This will switch you to a new branch named `my_new_branch_2`. Here we'll be simulating one of two things. Either:
1. You're working on two features at the same time, and don't want one to interfere with the other, or
2. A collaborator on your hack is working on a feature and will make a pull request when it's done

Now pick a new file to edit. Maybe you want to tweak one of mario's actions. Or you want to put in a debug L to Levitate code. After it's done, commit it.

[See it in action!](https://asciinema.org/a/R6PNTcUijBYXkbQKN01e5B9eQ)

Note: I use
```
git add path/to/file
```
because I only change one file. If you change more than one file in one commit, you can grab them all in one go using
```
git add .
```
---
## Lesson 5: Merge your changes together!

Now run 
```
git checkout master
```
to go back to master. We will be merging in the new branches one at a time using
```
git merge my_new_branch
git merge my_new_branch_2
```
If a text editor pops up, press Ctrl-X to close out of it. Now check the `git log`. Both of your "features" should now be merged into your main branch!

**Pro Tip**: You're not limited to only two branches. Make as many branches as you want, and merge them one at a time whenever you're ready! With this method you'll also learn about Merge Conflicts, which will help you become better at maintaining your own code!

[See it in action!](https://asciinema.org/a/cFmBm4K3WAgjWuL0pqCsQFpTQ)

---
## Lesson 6: Putting your changes on GitHub

Git stores all your changes locally, so how are you supposed to sync your changes? Of course, by hosting a server that you and collaborators can access and sharing the password/SSH keys to it, making sure that server is always online so that you can commit to it whenever you want!

Just kidding! GitHub does all of that for you! Let's see how to do that (_NOTE: If you're interested in creating a personal project instead of contributing back to the main HackerSM64 repo, [follow this guide](https://github.com/HackerN64/HackerSM64/wiki/Creating-a-New-Git-Remote) instead!_)
1. On GitHub, go to [HackerSM64's page](https://github.com/HackerN64/HackerSM64/)
2. Hit the Fork button on the top right corner
3. On your new forked repo, and under the green Code button, copy the SSH link and put it somewhere for later
4. Follow [This tutorial](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to get a new SSH key, and [this tutorial](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) to allow your GitHub account to use that key
5. Run
```
git remote add my_remote_name (your GitHub SSH link from step 3)
git push my_remote_name master
```
6. Go to your GitHub fork, and voila! Your changes are there!

[See it in action!](https://asciinema.org/a/68rHMs2uFG2pqhG5XsWO9ChLW)

---

### Congratulations! You now know what Git can do, and are ready to use it to create awesome HackerSM64 hacks (and other software projects)!