 Y-Bot runs on a 4GB 2 CPU Unbuntu 16.04 server using AWS Lightsail instance. These instructions are for installing onto this instance. Given the many different ways of running Linux daemons, this is not the only way, just the only way I use !

First provision an AWS Server instance. Y-Bot is quite a memory intensive app and therefore I recommend the 4GB, 2 CPU instance at approx $40/month. I also include a static IP address so that I can make Y-Bot demonstration publicly available.

Once provisioned, use the SSH client to log in to your new server

First we need to set up the system. Make sure all out repos are up to date
```bash
sudo apt-get update
```

If you don't intend to host anything else then you can skip the section on apache install, otherwise
```bash
sudo apt-get install apache2
sudo apache2ctl configtest
sudo nano /etc/apache2/apache2.conf 
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl daemon-reload
```

Next for Y-Bot we need Python 3.6 or greater. For Ubuntu 16.04, this requires the following commands
```bash
sudo add-apt-repository ppa:jonathonf/python-3.6
sudo apt-get update
sudo apt-get install python3.6
sudo ln -s /usr/bin/python3.6 /usr/bin/python3
python3
```

Next we need Git installing to make sure we can pull down from github
```bash
sudo apt-get install git
```

Once Git is installed we can download the latest and greatest code from Github
```bash
cd /opt
mkdir program-y
cd program-y
git init .
git remote add program-y https://github.com/keiffster/program-y
git pull program-y master
```

Next make sure that the script is executable, so lets set the executable flag
```
chmod +x /opt/program-y/bots/y-bot/servusai.sh
```

Next we need Pip, and the Python 3 version of it
```bash
sudo apt-get install python3-pip
pip3 install --upgrade pip
pip3 install -r requirements.txt 
```

Now we have a full Y-Bot install and all dependencies installed, lets create Linux daemon to keep running Y-Bot when we log out
```bash
cd bots/y-bot
sudo cp servusai.service /etc/systemd/system/servusai.service
sudo systemctl daemon-reload
sudo systemctl enable servusai.service
sudo systemctl start servusai.service
systemctl status servusai.service
```

If we make any further mods we can restart the server and pick up the new config and code changes with the following
```bash
sudo systemctl restart servusai.service
```

If anything goes wrong, you can check the systemd logs with the following command
```bash
journalctl -u servusai.service
```