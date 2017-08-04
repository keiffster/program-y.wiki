# Bot Configuration Overrides

Bot configuration consists of a number of options which control the overall behaviour of the chat bot, it is made up of core settings and also the following sub sections

* [Spelling](./Config_Bot_Spelling)

## Core Settings
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>license_keys</td>
    <td>Path to location of license keys. Note, but the very nature of this file its it kept out of
        the fit repo. See documentation on 3rd party license keys for format of file
    </td>
    <td>$BOT_ROOT/config/license.keys</td>
    <td>None</td>
  </tr>
 <tr>
    <td>prompt</td>
    <td></td>
    <td>>>></td>
    <td>>>></td>
  </tr>
 <tr>
    <td>initial_question</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>default_response</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>empty_string_srai</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>exit_response</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>override_predicates</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>max_question_recursion</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>max_question_timeout</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>max_search_depth</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
 <tr>
    <td>max_search_timeout</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

</table>

## Example Configuration Section
```
bot:
    license_keys: $BOT_ROOT/config/license.keys
    prompt: >>>
    initial_question: Hi, how can I help you today?
    default_response: Sorry, I don't have an answer for that!
    empty_string_srai: YEMPTY
    exit_response: So long, and thanks for the fish!
    override_predicates: true
    max_question_recursion: 1000
    max_question_timeout: 60
    max_search_depth: 100
    max_search_timeout: 60
```
