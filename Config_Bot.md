pi# Bot Configuration Overrides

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
    <td>Command prompt to show where to type a question into</td>
    <td>>>></td>
    <td>>>></td>
  </tr>
 <tr>
    <td>initial_question</td>
    <td>When the bot starts up, what question does it start with</td>
    <td>What can I do for you?</td>
    <td>Hello</td>
  </tr>
 <tr>
    <td>default_response</td>
    <td>If the bot does not find an answer then display the default response</td>
    <td>Sorry I don't have an answer for that</td>
    <td>Empty String</td>
  </tr>
 <tr>
    <td>empty_string_srai</td>
    <td>Alternative to default_response, if the bot returns an empty string, then this points to an srai grammar to execute</td>
    <td>YPROGRAM_EMPTY</td>
    <td>None</td>
  </tr>
 <tr>
    <td>exit_response</td>
    <td>When you exit the console, typically with Ctrl-C, what should the bot end with</td>
    <td>So long, and thanks for all the fish!</td>
    <td>Bye!</td>
  </tr>
 <tr>
    <td>override_predicates</td>
    <td>Predicates are default values loaded at system startup, if this flag is set to true then your grammars can override these values. Useful in some circumstances, but typically best kept as false</td>
    <td>True</td>
    <td>False</td>
  </tr>
 <tr>
    <td>max_question_recursion</td>
    <td>If the same question keeps repeating itself, then your bot can enter into an infinite loop. This count is the number of times the bot can ask itself questions before it exits. This typically occurs when you have an SRAI grammar which resolves to itself.</td>
    <td>100</td>
    <td>100</td>
  </tr>
 <tr>
    <td>max_question_timeout</td>
    <td>An alternative to max_question_recursion, is to timeout the question being asked after a specific amount of time. A default of -1 means no timeout</td>
    <td>1</td>
    <td>-1</td>
  </tr>
 <tr>
    <td>max_search_depth</td>
    <td>As well as tracking the number of questions, the system also tracks the depth the search is taking down the parse tree. A useful way to keep the searches light and shallow.</td>
    <td>66</td>
    <td>100</td>
  </tr>
 <tr>
    <td>max_search_timeout</td>
    <td>An alternative to max_search_depth is to timeout after a complex search reaches a certain time limit. This is useful when you have very deep grammars and lots of srai and extensions which can be CPU intensive.A default of -1 means no timeout</td>
    <td>1</td>
    <td>-1</td>
  </tr>
 <tr>
    <td>tab_parse_output</td>
    <td>If you are running in debug mode, then to help understand what is going on the parser tabs the output for every step in depth down the parse tree. This however requires the creation of the tab string at multiple times which can add to the overall processing. Switching it off removes the tabs</td>
    <td>[True|False]</td>
    <td>False</td>
  </tr>


</table>

## Example Configuration Section
```yaml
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
