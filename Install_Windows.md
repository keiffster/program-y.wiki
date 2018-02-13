# Installation Instructions

Install Python 3

Install Git

Setup Git Local Repo

Connect Repo to Remote Repo

Clone source code from GitHub

Install Python Dependencies

Once Git is installed we can download the latest and greatest code from Github
```bash
cd /opt
mkdir program-y
cd program-y
git init .
git remote add program-y https://github.com/keiffster/program-y
git pull program-y master
```
Next, we need Pip and the Python 3 version of it. Once this is installed we can install all of the necessary Python dependencies.
```bash
sudo apt-get install python3-pip
pip3 install --upgrade pip
pip3 install -r requirements.txt 
```
We can now install and configured all of the clients starting with the REST service.

**Next:** [Running Windows Client](./Running_Windows)