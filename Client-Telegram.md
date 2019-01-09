The Telegram Client provides a way for a [Telegram Messenger](https://telegram.org/) to interact with a bot client. 

To begin, you'll need an Access Token. Read and follow the [Introduction to the API](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Introduction-to-the-API) on the Telegram Developer website. When you are ready you then need to create an Access Token, which do by talking to the @BotFather via Telegram Messenger and follow a few simple steps.

Once you have your access token, you need to add an entry into the license.kets file
```ini
TELEGRAM_TOKEN = XXXXXXX
```
Other than this, Telegram client needs little configuration apart from which message to return if you send it an unknown command. This can be configured by adding the following client configuration to config.yaml
```yaml
telegram:
  unknown_command: Sorry, that is not a command I have been taught yet!
```
Once done, you can use the following script to run the Telegram client
```bash
#! /bin/sh
clear
export PYTHONPATH=../../src:.
python3 ../../src/programy/clients/telegram_client.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```