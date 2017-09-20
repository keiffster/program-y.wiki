# Index
This is the list of all currently supported AIML Pattern Matching tags by Program-Y

* [bot](#bot)
* [iset](#iset)
* [oneormore](#oneormore)
* [priority](#priority)
* [regex](#regex)
* [set](#set)
* [template](#template)
* [topic](#topic)
* [that](#that)
* [word](#word)
* [zeroormore](#oneormore)

# Descriptions

This section provides detailed descriptions and examples for all currently supported AIML pattern nodes. The number after the name in [] brackets indicates which version of AIML the tag first appeared.


<table>
  <tr>
    <th>Tag</th>
    <th>Description</th>
    <th>Example</th>
    <th>AIML Version</th>
  </tr>
  <tr>
    <td>word</td>
    <td>A single word</td>
    <td>&lt;pattern&gt;HELLO&lt;/pattern&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>priority</td>
    <td>A single word, but takes higeher precedence order in matching</td>
    <td>&lt;pattern&gt;$HELLO&lt;/pattern&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>oneormore</td>
    <td>Matches zero or more words before next match or end of sentence</td>
    <td>&lt;pattern&gt;$HELLO *&lt;/pattern&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>zeroormore</td>
    <td>Matches zero or more words before next match or end of sentence</td>
    <td>&lt;pattern&gt;$HELLO #&lt;/pattern&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>set</td>
    <td>Checks if a specific word is a member of the named set</td>
    <td>&lt;pattern&gt;I LIKE &lt;set name="colours" /&gt;&lt;/pattern&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>bot</td>
    <td>Checks is a specific word matches a bot predicate</td>
    <td>&lt;pattern&gt;I LIKE &lt;bot name="programminglanguage" /&gt;&lt;/pattern&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>topic</td>
    <td>Matchings the pattern if the topic previously set matches the topic specified</td>
    <td>&lt;topic&gt;FISHING&lt;template/&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>that</td>
    <td>Matches the pattern if the previous response from the bot matches the sentence in the that tags</td>
    <td>&lt;that&gt;Hello&lt;that/&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>template</td>
    <td>The text to output if the sentence matches this category pattern</td>
    <td>&lt;template&gt;Hi there!&lt;template/&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
 </table>


# Program-Y Extension Tags

Program-Y comes with its own set of additional tags which are not part of the official AIML 2.x spec, but have been added to make my life easier creating grammars. Use them if you are only ever going to use Program-Y, otherwise stick to the AIML 2.x compliant tags above.

<table>
  <tr>
    <th>Tag</th>
    <th>Description</th>
    <th>Example</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>iset</td>
    <td>Matches a single word against one of words in the set of words contained in the 'words' attribute</td>
    <td>&lt;pattern&gt;I AM A &lt;iset words="man, woman" /&gt;&lt;/pattern&gt;</td>
    <td>Program-Y</td>
  </tr>
  <tr>
    <td>regex</td>
    <td>Matches a word agains the pattern specified</td>
    <td>&lt;pattern&gt;ROMAN NUMERAL &lt;regex pattern="^[IVXCDM]*$" /&gt;&lt;/pattern&gt;</td>
    <td>Program-Y</td>
  </tr>
  <tr>
    <td>regex</td>
    <td>Matches a word against a template pattern stored in a regex.txt file. This files allows the pattern to be defined once and used in many place</td>
    <td>&lt;pattern&gt;ROMAN NUMERAL &lt;regex template="romannumeral" /&gt;&lt;/pattern&gt;</td>
    <td>Program-Y</td>
  </tr>
</table>


