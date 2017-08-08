# Brain File Configuration Settings

```
    files:
        aiml:
            files: $BOT_ROOT/aiml
            extension: .aiml
            directories: true
            errors: /tmp/y-bot_errors.txt
            duplicates: /tmp/y-bot_duplicates.txt
        sets:
            files: $BOT_ROOT/sets
            extension: .txt
            directories: false
        maps:
            files: $BOT_ROOT/maps
            extension: .txt
            directories: false
        denormal: $BOT_ROOT/config/denormal.txt
        normal: $BOT_ROOT/config/normal.txt
        gender: $BOT_ROOT/config/gender.txt
        person: $BOT_ROOT/config/person.txt
        person2: $BOT_ROOT/config/person2.txt
        predicates: $BOT_ROOT/config/predicates.txt
        pronouns: $BOT_ROOT/config/pronouns.txt
        properties: $BOT_ROOT/config/properties.txt
        triples: $BOT_ROOT/config/triples.txt
        preprocessors: $BOT_ROOT/config/preprocessors.conf
        postprocessors: $BOT_ROOT/config/postprocessors.conf
```

## AIML Files
There are 2 variants of this config, the first loads all aiml files found in the directory specified in the 'files' attribute, and optionally all files containted in all sub directories if 'directories' is true
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td>Directory containing aiml files to load</td>
    <td>/user/data/aiml</td>
    <td>.</td>
  </tr>
  <tr>
    <td>extension</td>
    <td>Extension of files to load</td>
    <td>aiml</td>
    <td>aiml</td>
  </tr>
  <tr>
    <td>directories</td>
    <td>Recursively search and load all aiml files in sub folders of the main folder specified in 'directories'</td>
    <td>true</td>
    <td>true</td>
  </tr>
  <tr>
    <td>errors</td>
    <td>Path to a file to write all errors as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>duplicates</td>
    <td>Path to a file to write all duplicates as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
</table>

The alternative is to load a single aiml file by using the 'file' attribute ( note the missing 's' ). In this case directories and extension are ignored and the 'file' attribute must refer to a valid aiml file
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>file</td>
    <td>Full path to a single aiml file to load</td>
    <td>/usr/data/aiml/animal.aiml</td>
    <td>None</td>
  </tr>
  <tr>
    <td>errors</td>
    <td>Path to a file to write all errors as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
  <tr>
    <td>duplicates</td>
    <td>Path to a file to write all duplicates as they are found</td>
    <td>/usr/data/errors.txt</td>
    <td>None</td>
  </tr>
</table>

## Set Files
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>extension</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>directories</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Map Files
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>files</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>extension</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>directories</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Substitution Files
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>denormal</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>normal</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>gender</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>person</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>person2</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>predicates</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>pronouns</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>properties</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>triples</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Processor Files
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>preprocessors</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>postprocessors</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
