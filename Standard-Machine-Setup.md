## Prerequisites

* Tomcat v7
* Eclipse Mars, with J2EE
* Docker Toolkit

## Install the ToolTwist Plugin into Eclipse:

    $ cd /Applications/Eclipse.app/Contents/Eclipse/plugins   (or wherever Eclipse has been installed)
    $ curl -O http://tooltwist.github.io/tooltwist-plugin/com.tooltwist.tooltwistPlugin_8.5.0.20160808.jar

## Create standard directories

    $ mkdir -p ~/Configs ~/Configs-special
    $ sudo mkdir -p /Development
    $ sudo chown `whoami` /Development

## Install Golang

See http://www.slideshare.net/giancosta86/goclipse-setup-tutorial-42134918

