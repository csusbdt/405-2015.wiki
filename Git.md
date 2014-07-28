## Overview

Git is a version control system that software developers use to manage source code.
Most developers use Git or something similar to it.
For this reason, it is useful to  become familiar with its basic operations,
which you will do in this course.

The Git version control system was originally developed to manage the Linux kernel.
Since then, it has become widely used for many projects,
both open and closed source.
In this course, you will submit your work on assignments by committing them into 
a remote Git repository that I set up for you.

In order for me to create a remote Git repository for you,
I need a copy of the public key on the computer your Git client
program uses when connecting to remote hosts.
After I receive this from you, I will create an empty
remote repository for you to push commits into and then
I will send you instructions on how to clone 
this repository onto your local computer.
In the top level of this cloned repository, 
you will create a folder for each assignment that you complete.

## Instructions (step 1)

Follow [these Git submission instructions](https://github.com/csusbdt/centos/blob/master/GIT-SUBMISSION.md)
to prepare your system for using Git in this course.
Make sure that you send me your public key as explained in these instructions.

While you are waiting to receive a git clone command from me,
complete <a href="http://try.github.io/levels/1/challenges/1">the 
TryGit tutorial</a>.

After completing the TryGit tutorial, familiarize yourself with
<a href="http://git-scm.com/doc">the documentation for Git</a>
and <a href="http://git-scm.com/book">the Git book</a>.
If you want to thoroughly understand Git, you should carefully read 
<a href="http://git-scm.com/book/en/Git-Internals">Chapter 9 on Git Internals</a>.
</p>

## Instructions (step 2)

You need to wait for me to send you the clone command to create your repository
before you begin step 2 of these instructions.

After you receive the email, run the command I give you in your home directory.
It will look something like the following.

~~~~
cd ~
git clone your_name@139.182.134.81:405.git
~~~~

This will create a folder named <em>405</em> in your home directory,
so <span class="warning">make sure this folder 
does not exist prior to running the command.</span>
From this point on, I will refer to this folder by the expression
<em>~/405</em>.

> The git tutorials and git book talk about the <code>git init</code> command,
and you may have experimented with it. 
However, do not use <code>git init</code> to create the <em>~/405</em> folder.
Instead, rely on the <code>git clone</code> command to create this folder for you.
In our case, git clone is a simpler alternative to the git init command.

> Tilda <em>~</em> represents a home directory on Unix-like
operating systems such as Linux and OS X.

In <em>~/405</em> you will see a file named README.md, 
which contains some instructions
to help you configure git on your system.
Read and follow these instructions.

The file's extension <em>.md</em> stands for <em>markdown</em>,
which is a markup language that's designed to be readable in both raw and interpreted forms.
You can think of it as a lightweight substitute for HTML that many programmers use.
You should read about 
<a href="http://daringfireball.net/projects/markdown/syntax">the Markdown syntax</a>,
because each assignment folder that you create should contain a README.md file.

For this assignment, create a folder named <em>git</em> within <em>~/405</em>.

In <em>~/405/git</em> create a file README.md that describes the documentation you read
and the experiments that you performed while completing this assignment.

Also in <em>~/405/git/README.md</em> add a link to your Code School report card,
which shows that you have completed the Try Git tutorial.
The report card is private by default;
you need to change this to public so that we can verify that you completed the tutorial.
<a href="http://www.codeschool.com/users/csusbdt">Here is my report card</a>.

Use the following commands to push changes to your README.md file to your remote repository.

~~~~
cd ~/405
git add git/README.md
git commit -m "completed git assignment"
git push
~~~~

## Assignment folder

When you are finished with this assignment, 
<code>~/405/git</code> should contain the following file.

* README.md
