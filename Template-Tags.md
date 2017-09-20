## Word [1.0, 2.0]
One of more words to return as the response to the matched pattern
```xml
<category>
    <pattern>HELLO</pattern>
    <template>Hi there!</template>
</category
```

## Random [1.0, 2.0]
Randomly selects one of child `<li>` tags
```xml
<category>
    <pattern>HELLO</pattern>
    <template>
        <random>
             <li>Hi there!</li>
             <li>Hello</li>
             <li>Greetings</li>
    </template>
</category
```

<table>
  <tr>
    <th>Tag</th>
    <th>Description</th>
    <th>Example</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>word</td>
    <td>One of more words to return as the response to the matched pattern</td>
    <td>&lt;template&gt;Hello&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>random</td>
    <td>Randomly selects one of child &lt;li&gt; tags</td>
    <td>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<aiml version="2.0">
</aiml>
```
    </td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>condition</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>srai</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>sraix</td>
    <td></td>
     <td>&lt;template&gt;XXX&lt;/template&gt;</td>
   <td>2.0</td>
  </tr>
  <tr>
    <td>get</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
   <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>set</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>map</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>bot</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>think</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>normalize</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>denormalize</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>person</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>person2</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>gender</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>sr</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>id</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>size</td>
    <td></td>
     <td>&lt;template&gt;XXX&lt;/template&gt;</td>
   <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>vocabulary</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>eval</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>explode</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>implode</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>program</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>lowercase</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>uppercase</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>sentence</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>formal</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>that</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>thatstar</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>topicstar</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>star</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>input</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>request</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>response</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>date</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>interval</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>system</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>learn</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>learnf</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>first</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>2.0</td>
  </tr>
  <tr>
    <td>rest</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>oob</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
  <tr>
    <td>xml</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>1.0, 2.0</td>
  </tr>
</table>

## ProgramY Extensions

<table>
  <tr>
    <th>Tag</th>
    <th>Description</th>
    <th>Example</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>extension</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>Program-Y</td>
  </tr>
  <tr>
    <td>log</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>Program-Y</td>
  </tr>
  <tr>
    <td>authorise</td>
    <td></td>
    <td>&lt;template&gt;XXX&lt;/template&gt;</td>
    <td>Program-Y</td>
  </tr>

</table>


