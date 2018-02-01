Facebook Client

https://www.twilio.com/blog/2017/12/facebook-messenger-bot-python.html

Requires ngrok on local machine

```yaml
facebook:
  host: 127.0.0.1
  port: 5000
  debug: false
```

```ini
FACEBOOK_ACCESS_TOKEN = XXXX
FACEBOOK_VERIFY_TOKEN = YYYY
```

```bash
ngrok http 5000
```

```bash
#! /bin/sh
clear
export PYTHONPATH=../../src:.
python3 ../../src/programy/clients/facebook.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```

Needs the server running on HTTPS !!!!
