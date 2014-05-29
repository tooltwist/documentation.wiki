Here we describe the steps for a simple web design project, from creation through to deployment, using the ToolTwist v8.3.

### Prerequisites

- Java 1.7+
- NodeJs and npm
- ImageMagick
- Ruby

### Check the Designer runs
_If you've already run the Standalone Designer on your machine you can skip this step._

Install the Standalone Designer:

    # npm install -g tooltwist

Test it with the demo project:

    # cd /tmp
    # tooltwist -r https://github.com/tooltwist/ttdemo.git

This will check the various projects out of github and repositories, then build and run the ToolTwist Designer. You can run the Designer in your browser at `http://localhost:8080/ttsvr/login`.

First time you log in the images will be missing. They can be created using the menu option ___misc->Generate Images___. If this doesn't work then you probably don't have _Imagemagick_ installed on your machine properly.

Once you finish, stop the Designer server using Ctrl-C.


## Creating a new Web Design project
These steps create a default web design project, then add it to a repository

#### Check out the script

    # git clone git@github.com:tooltwist/new-webdesign-project.git

#### Create the project
The following examples create a new project named _myProject_, but replace this with you own project name.

    # cd /tmp/new-webdesign-project
    # npm update
    # node new-webdesign-project.js templates/demo-site /tmp myProject

#### Push to Github
The new project needs to be pushed to Github, so it can be pulled out using the Standalone Designer.

1. First create the project in Github (`http://www.github.com`), without a README file.
2. Next push the project to Github:

        # cd /tmp/myProject
        # git init; git add .; git commit -m "first commit"
        # git remote add origin https://github.com/<repository-name>/myProject.git
        # git push -u origin master


### Run the Designer

    # cd /tmp
    # tooltwist -r https://github.com/<repository-name>/myProject.git

## Create a Mustache page
A Mustache page contains the headers and footers for a page.

1. Create the new page using __New...__, then _Mustache Page Widget_.
1. Select the pages library, and enter the name for the new page.


## Create a Mustache widget



## Create a page template
A template may be used by many pages, and if the template is changed, all the pages that use it will also change. For this reason, great care is needed while working on templates.


## Push changes to the repository


## Deploy using Controller v8.3


## Set up a Staging Server

