
## List Processing

* implode
* explode
* first
* rest

## Implode

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <implode><star /></implode>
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

## Explode

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <explode><star /></explode>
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

## First

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <first><star /></first>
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

## Rest

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <rest><star /></rest>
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
[Back to Tutorial](./AIML-Tutorial) | [Back - Grammar Manipulation)](./Tutorial-Langauge-Grammar-Manipulation) | [Next - Knowledge Management](./Tutorial-Knowledge)
