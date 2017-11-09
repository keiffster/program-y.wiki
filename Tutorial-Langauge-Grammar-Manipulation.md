# Grammar Manipulation

* normalize
* denormalize
* person
* person2
* gender

## Normalize

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <normalize><star /></normalize>
    </template>
</category>
```
	
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```

## Denormalize

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <denormalize><star /></denormalize>
    </template>
</category>
```
	
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```

## Person

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <person><star /></person>
    </template>
</category>
```
	
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```


## Person2

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <person2><star /></person2>
    </template>
</category>
```
	
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```


## Gender

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <gender><star /></gender>
    </template>
</category>
```
	
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```

***
[Back to Tutorial](./AIML-Tutorial) | [Back - Text Translation](./Tutorial-Text-Translation) | [Next - List Processing](./Tutorial-List-Processing)