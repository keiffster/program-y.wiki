# Installation on Ubuntu Using Git

Before you install Programy on Ubuntu you need to check that you have the pre-requisites installed, 
named Python 3.x and Pip. Installation instructions for Ubuntu can be found in [Ubuntu Prerequisites](Install_Linux_PreReqs)

## Installing via Git
The code for Program-Y and all the various bots are stored on GitHub, if you want to get the best experience, you ideally should clone the code from GitHub and then use git to pick up updates regularly. To install Git use the following on Ubuntu ( other Linux's exist )

    sudo apt-get update
    sudo apt-get install git

## Install Source Code
There are a number of ways to get started with Program-Y depending upon you experience of Python 3.x, Chatbots, AIML etc, you can either close the repository, or download a copy of the code as a .zip or .tar.gz file

### Clone Git
The following commands will get you a full update copy of the code from MASTER. Choose a folder to store Program-Y in and initialise git, then create a link to the remote Github repository, and finally pull the latest code from MASTER

    git init .
    git remote add github https://github.com/keiffster/program-y.git
    git pull github master

You can then use 'git pull' each time there is a new release to MASTER
