## Properties
```xml
    <bot name="someproperty" />
```

```yaml
brain:
    files:
        properties: $BOT_ROOT/config/properties.txt
```

```text
name:Y-Bot
firstname:Y
middlename:AIML
lastname:BoT
fullname:Y-Bot

nationality:Scottish
ethnicity:Electronic
gender:male
species:robot
personality:helpful and fun
type:asexual
lattitude:asexual
orientation:electronic devices
```

## Variables
### Global
```
    <set name="someproperty">somevalue</set>
    <get name="someproperty" />
```
### Local
```
    <set var="somevar">somevalue</set>
    <get var="somevar" />
```

For more information on using variables see [set](./Template-Tags#set) and [get](.//Template-Tags#get) and for more information on how to use properties see [bot](./Template-Tags#bot)

***
[Back to Tutorial](./AIML-Tutorial) | [Back - Maps](./Tutorial-Maps) | [Next - Conditionals](./Tutorial-Conditions)