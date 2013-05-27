Github wikis are actually their own git repositories. If you go to a wiki page for your project on Github, you'll see menu items _Home_, _Pages_, _Wiki History_, and... _Git Access_. Click on that tab and you will see the URL for the wiki's github repo.

### Cloning a project with submodules
If you clone a project and it has an empty directory _projectName_.wiki, then it is already set up with a submodule for the wiki (see below for what this means). You'll need to update that wiki repository directory:

    $ git submodule init
    Submodule 'tea.wiki' (https://github.com/tooltwist/tea.wiki.git) registered for path 'tea.wiki'
    
    $ git submodule update
    Cloning into 'tea.wiki'...
    remote: Counting objects: 10, done.
    remote: Compressing objects: 100% (6/6), done.
    remote: Total 10 (delta 0), reused 4 (delta 0)
    Unpacking objects: 100% (10/10), done.
    Submodule path 'tea.wiki': checked out 'f4ad75061cec4213438e693284aafdc38a2c6a6e'

## Creating a submodule for the wiki
The wiki repo can be cloned into any place on your machine, but if you also have the source for the project on your machine, the best place to put the wiki's repo is directly under that project repo. Git allows you to do this as a _submodule_.

Normally, if you place a git repository B within the hierarchy of git repository A, then repository A would include it's own files and also the files from B. We don't want the wiki files to be duplicated in our source code project, and we can indicate that to git using a submodule. Submodules are described well [here](http://git-scm.com/book/en/Git-Tools-Submodules).

The following example shows how you would create a wiki submodule under a project named _tea_.

    $ cd tea
    
    $ git remote -v
    origin	https://github.com/tooltwist/tea.git (fetch)
    origin	https://github.com/tooltwist/tea.git (push)
    
    $ git submodule add https://github.com/tooltwist/tea.wiki.git
    Cloning into 'tea.wiki'...
    remote: Counting objects: 6, done.
    remote: Compressing objects: 100% (3/3), done.
    remote: Total 6 (delta 0), reused 0 (delta 0)
    Unpacking objects: 100% (6/6), done.

We can now see the two git repositories, one beneath the other.

    $ ls -la
    total 24
    drwxr-xr-x  10 philipcallender  staff   340 27 May 18:13 .
    drwxr-xr-x  32 philipcallender  staff  1088 25 May 03:01 ..
    drwxr-xr-x  15 philipcallender  staff   510 27 May 18:13 .git
    -rw-r--r--   1 philipcallender  staff    40 27 May 18:07 .gitignore
    -rw-r--r--   1 philipcallender  staff    89 27 May 18:13 .gitmodules
    ...
    drwxr-xr-x   5 philipcallender  staff   170 27 May 18:14 tea.wiki
    
    $ ls -la tea.wiki/
    total 16
    drwxr-xr-x   5 philipcallender  staff  170 27 May 18:14 .
    drwxr-xr-x  10 philipcallender  staff  340 27 May 18:13 ..
    -rw-r--r--   1 philipcallender  staff   69 27 May 18:13 .git
    -rw-r--r--   1 philipcallender  staff  938 27 May 18:13 Home.md

**Note** that these two repositories now operate independently in regard to Github. If you make changes to the wiki, you will need to commit them, separately to the main project.

The main project however will remember the version of the wiki in use whenever your make a commit. It is possible to have the main project update the wiki repo using `git submodule update`, but it can lead to confusing syncing issues, so at this point it's probably best to forget about that.


## Running the wiki locally
An tool named [Gollum](https://github.com/gollum/gollum) allows you to edit your wiki locally from a webserver running on your own machine, exactly the same as on Github.

To install Gollum:

    $ sudo gem install gollum
    Password:
    Successfully installed gollum-2.4.13
    1 gem installed
    Installing ri documentation for gollum-2.4.13...
    Installing RDoc documentation for gollum-2.4.13...

To run Gollum, go to your wiki directory (e.g. tea.wiki) and fire it up. Before you do this though, it's a good idea to pull the latest changes from github.

    $ cd tea
    $ git pull
    $ gollum

You can then access your wiki at [http://localhost:4567] and make changes as if you were accessing the wiki at github.com. Don't forget to commit and push any changes to github when you are finished.

--