# Logging Configuration

Program-Y using Python logging for all logging output. For a full description of how to specify logging configuration options see the [Python Logging Documentation](https://docs.python.org/3/library/logging.config.html#user-defined-objects)

The current logging file is as follows and is a good start which logs all output to /tmp/y-bot.log

```yaml
    version: 1
    disable_existing_loggers: False

    formatters:
      simple:
        format: '%(asctime)s  %(name)-10s %(levelname)-7s %(message)s'

    handlers:
      file:
        class: logging.handlers.RotatingFileHandler
        formatter: simple
        filename: /tmp/y-bot.log

    root:
      level: DEBUG
      handlers:
          - file
```