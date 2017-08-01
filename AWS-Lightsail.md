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
```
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

**Next:** [Running on AWS Lightsail](./Running_Lightsil)