* lowercase
* uppercase
* sentence
* formal

## Lowercase

```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <lowercase><star /></lowercase>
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

## Uppercase

```xml
<category>
    <pattern>MY SURNAME IS *</pattern>
    <template>
        Hello Mr <uppercase><star /></uppercase>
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

## Sentence

```xml
<category>
    <pattern>Create a sentence with the word *</pattern>
    <template>
        <sentence>HAVE you Heard ABouT <star/></sentence>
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

## Formal

```xml
<category>
    <pattern>MY NAME IS * * </pattern>
    <template>
        Hello Mr <formal><star /></formal> <formal><star index="2"/></formal>
    </template>
</category>

```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>> XXX
YYY
```

***
[Back to Tutorial](./AIML-Tutorial) | [Back - Conversations](./Tutorial-Conversations) | [Next - Grammar Manipulation](./Tutorial-Langauge-Grammar-Manipulation)