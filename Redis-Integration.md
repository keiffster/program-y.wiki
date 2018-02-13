From version 1.10.0, Program-Y shops with the ability to start using Redis as a cache for conversations. This is primarily for when using the Sanic REST client, which runs multiple clients as separate processes. Unless you have your web server set up with sticky sessions, then multiple calls during the same session can end up being passed to different processes. As each instance of Program-Y maintains a conversation, using the likes of Sanic requires it to make the conversations available to all processes. We do this through caching the conversation in Redis and reloading each time we change conversation properties.

Install Redis
```bash
```

Running Redis
```bash
```

Configuration Program-Y
```xml
```
