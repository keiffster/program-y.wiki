## Variables
Variables provide a way to retain values during the execution of a conversation. There are 2 types of variables
* Global - Retain the value for the duration of the conversation and are persistent between bot execution
* Local - Only relevant to the current question and answer. Not persisted between not executions.
Varaibles are accessed by using the `get` and `set` aiml tags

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
[Back to Tutorial](./AIML-Tutorial) | [Back - Properties](./Tutorial-Properties) | [Next - Conditions](./Tutorial-Conditions)