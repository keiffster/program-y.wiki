# Brain Configuration Defaults

These options control some of the default values the bot responds with when something is undetermined

```yaml
bot:
  defaults:
    default-get: unknown
    default-property: unknown
    default-map: unknown
```

* **default-get** - if the '<get>' tag failed to find a value, this the value that is returned. If not defined if defaults to 'unknown' 
* **default-property** - if the '<property>' tag failed to find a value, this the value that is returned. If not defined if defaults to 'unknown' 
* **default-map** - if the '<map>' tag failed to find a value, this the value that is returned. If not defined if defaults to 'unknown'
