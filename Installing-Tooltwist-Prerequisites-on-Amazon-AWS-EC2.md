#Installing Tooltwist Prerequisites on Amazon AWS EC2
Tooltwist requires at least the following prerequisites for it to run correctly.  The installation of these prerequisites may vary depending on the version being installed or the version of Mac OSX running on your computer.  This list will link to the installation instructions at the time of this writing.  Please feel free to update the links when they become obsolete.

1. [Node and NPM](#install-node-and-npm)
1. [Git](#install-git) - used for source control during development'

## Install Node and NPM
An Enterprise Linux and Fedora NodeJS installer has been created by the NodeJS team.  The steps to install it are very straightforward.  Simply go to: [Enterprise Linux and Fedora](https://nodejs.org/en/download/package-manager/#enterprise-linux-and-fedora)

Make sure to install:

* The latest LTS version (not the stable)
* The optional build tools (will be used for native modules)

> **Note:** Unless you have a very good reason to use the latest stable version, the LTS version is the version of NodeJS that will be receiving support for a longer term, thus your applications will remain working on that version longer than when you are using the stable releases which may change more frequently thus may increase the risk of some parts of your application breaking.

To verify your installation, issue these commands on the console:

```sh
$ npm -v
2.14.20
$ node -v
v4.4.0
```

## Install Git
Git is the preferred source control system we are using for most if not all Tooltwist projects.  The installation is quite straightforward.  The git installer is available at: [Download for Linux and Unix](https://git-scm.com/download/linux).  Follow the steps there to install git on Fedora.
