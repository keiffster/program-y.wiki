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

## Installation using Pip
Programy is now available on PyPi and can be installed using pip command
```bash
pip3 install programy
```

### Virtual Environment
If you don't want to have ProgramY installed into you primary Python install, or just wanted to experiment with it in a sandbox, then I recommend using Python Virtual Environment as follows
```bash
> python3 -m venv ./programy

> cd programy/

> source bin/activate

> pip3 install programy

> python -m programy.chatbot
```
When you have finished with your virutal environment then you can deactive it as follows
```bash
deactivate
```

## Running ProgramY
Once installed, you can test that everything has been installed by running a very basic bot
```bash
python3 -m programy.chatbot
Running ProgramY Chatbot with default options....
Warning. No logging configuration file defined, using defaults...
No bot root argument set, defaulting to [.]
No configuration file specified, using defaults only !
WARNING:root:[Console] - No client configuration setting for license_keys
WARNING:root:No version info, defaulting to 2.0
WARNING:root:[Console] [bot] [brain] - No configuration setting for denormal
WARNING:root:[Console] [bot] [brain] - No configuration setting for normal
WARNING:root:[Console] [bot] [brain] - No configuration setting for gender
WARNING:root:[Console] [bot] [brain] - No configuration setting for person
WARNING:root:[Console] [bot] [brain] - No configuration setting for person2
WARNING:root:[Console] [bot] [brain] - No configuration setting for properties
WARNING:root:[Console] [bot] [brain] - No configuration setting for variables
WARNING:root:[Console] [bot] [brain] - No configuration setting for triples
WARNING:root:[Console] [bot] [brain] - No configuration setting for pre processors
WARNING:root:[Console] [bot] [brain] - No configuration setting for post processors
WARNING:root:Dynamic set NUMBER not defined, adding default implementation
WARNING:root:Dynamic set PLURAL not defined, adding default implementation
WARNING:root:Dynamic set SINGULAR not defined, adding default implementation
WARNING:root:Dynamic set SUCCESSOR not defined, adding default implementation
WARNING:root:Dynamic set PREDECESSOR not defined, adding default implementation
WARNING:root:[Console] [bot] - No configuration setting for spelling checker!
WARNING:root:Invalid Conversations file storage type [None]
ProgramY, App: v1.0.0 Grammar v1.0.0, initiated Wed Apr 11 15:35:37 2018
Hello
>>> 
```
This just show that no configuration file was specified for the bot and so all defaults where used.

The bot itself ship with a very basic grammar, as it any question and it responds with the same answer
```bash
ProgramY, App: v1.0.0 Grammar v1.0.0, initiated Wed Apr 11 15:35:37 2018
Hello
>>> Hi
Hi there, I'm ProgramY a AIML 2.x compliant chat bot. You have successfully installed me and can happily talk to me. Great news!. However right now, I am pretty limited in what I can say. Head over to GitHub and download and configure a brain by following the instructions at https://github.com/keiffster/program-y/wiki. Enjoy and welcome to the world of AIML!
>>> 
```

You are now ready to explore Programy and get it running using one of the many available clients
