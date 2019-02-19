# Client Configuration

Program-Y ships with a number of ways to run the bot. Each of these clients ( apart from Console ) have their own configuration. However there are some config options which are generic to all clients as follows

```yaml
        console:
          bot:  bot
          bot_selector: programy.clients.client.DefaultBotSelector
          renderer: programy.clients.render.text.TextRenderer
          scheduler:
            name: Scheduler1
            debug_level: 0
            add_listeners: True
            remove_all_jobs: True
```

Some clients then have additional configuration items specific to them
