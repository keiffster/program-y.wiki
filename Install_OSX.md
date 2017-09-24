# Prerequisites

There are a few things you really need to have installed before you start working with Program-Y, I would advise the follow

## Python3 and Pip3
Program-Y is written exclusively in Python 3.x so you are going to need this installed. It also uses a large number of external Python 3rd party libraries so you are also going to need Python 3 version of pip

On Linux ( other Linux's exist ), the following should get you sorted

```bash
sudo apt-get update
sudo apt-get install python3
sudo apt-get install python3-pip
```

## Git
The code for Program-Y and all the various bots are stored on GitHub, if you want to get the best experience, you ideally should clone the code from GitHub and then use git to pick up updates regularly. To install Git use the following on Ubuntu ( other Linux's exist )

```bash
sudo apt-get update
sudo apt-get install git
```

## Install Source Code
There are a number of ways to get started with Program-Y depending upon you experience of Python 3.x, Chatbots, AIML etc, you can either close the repository, or download a copy of the code as a .zip or .tar.gz file

### Clone Git
The following commands will get you a full update copy of the code from MASTER. Choose a folder to store Program-Y in and initialise git, then create a link to the remote Github repository, and finally pull the latest code from MASTER

```bash
git init .
git remote add github https://github.com/keiffster/program-y.git
git pull github master
```

You can then use 'git pull' each time there is a new release to MASTER

### Download source
Head over to https://github.com/keiffster/program-y and following green 'Clone or Download' button. Once you have the file on downloaded, uncompress into the folder of choice

## Directory Structure
Whichever option you choose, you end up with Program-Y installed on your file system. There are 3 top level folders to know about

* /bots - Contains a number of bots, all of which can be loaded by using the supplied scripts. To start check out Ybot which is the one I personally maintain and use to build extensions and grammars
* /docs - Github HTML root page, I doubt you'll ever need to work about this
* /src - The source code and unit tests for Program-Y

**Next:** [Running Program-Y on OSX](./Running_Posix)
