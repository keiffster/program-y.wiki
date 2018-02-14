[Slack Documentation](https://www.fullstackpython.com/blog/build-first-slack-bot-python.html)

```yaml
slack:
  polling_interval: 1
```

```ini
SLACK_TOKEN = XXXXXX
```

```bash
#! /bin/sh

clear

export PYTHONPATH=../../src:.

python3 ../../src/programy/clients/slack_client.py --config ./config.yaml --cformat yaml --logging ./logging.yaml
```