AWS Lightsail is designed to be the easiest way to launch and manage a virtual private server with AWS. For more information checkout AWS documentation [here](./https://aws.amazon.com/about-aws/whats-new/2016/11/introducing-amazon-lightsail/)

# Installation
To install Program-Y on an AWS instance, first provision your instance and then follow the instructions to SSH from the web page into your new instance. From there, follow these instructions

Install Python3, PIP3
```
> sudo yum install python35
> curl -O https://bootstrap.pypa.io/get-pip.py
> python3 get-pip.py  --user
```

Install Program-Y From GitHub
'''
> mkdir programy
> cd programy
> git init .
> git remote add programy  https://github.com/keiffster/program-y.git
> git pull programy master
```

Install Python 3 Requirements
```
pip3 install -r requirements.txt --user
```

Start Web Chat Client
```
> cd bots/y-bot
> ./y-bot_webchat.sh
```

To check Web Chat is running, head back to your Lightsail web page, from there click on the networking tab and you see the public IP address for your instance, e.g 54.165.69.123.

In a browser, type in http://54.165.69.123:5000 and you should be presented with the Web Chat web interface

Obviously, this IP address will only be valid for as long as the instance is running. If you want a longer lasting session, then think about allocating a static IP address via the console
