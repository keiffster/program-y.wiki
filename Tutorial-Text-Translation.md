
```xml
<category>
    <pattern>HELLO *</pattern>
    <template>
        <lowercase><star /></lowercase>
    </template>
</category>
```

```xml
<category>
    <pattern>MY SURNAME IS *</pattern>
    <template>
        Hello Mr <uppercase><star /></uppercase>
    </template>
</category>
```

```xml
<category>
    <pattern>Create a sentence with the word *</pattern>
    <template>
        <sentence>HAVE you Heard ABouT <star/></sentence>
    </template>
</category>
```

```xml
<category>
    <pattern>MY NAME IS * * </pattern>
    <template>
        Hello Mr <formal><star /></formal> <formal><star index="2"/></formal>
    </template>
</category>
```

***
[Back to Tutorial](./AIML-Tutorial) | [Back - Conversations](./Tutorial-Conversations) | [Next - Grammar Manipulation](./Tutorial-Langauge-Grammar-Manipulation)