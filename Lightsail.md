```
sudo yum install python35

 curl -O https://bootstrap.pypa.io/get-pip.py

python3 get-pip.py  --user

mkdir programy

cd programy

git init .

git remote add programy  https://github.com/keiffster/program-y.git

git pull programy master

pip3 install -r requirements.txt --user

cd bots/y-bot
./y-bot_webchat.sh
```