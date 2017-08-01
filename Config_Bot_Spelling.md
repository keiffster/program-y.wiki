# Bot Spelling Configuration

```
bot:
    spelling:
      classname: programy.utils.spelling.checker.SpellingChecker
      corpus: $BOT_ROOT/spelling/corpus.txt
      check_before: false
      check_and_retry: false
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>classname</td>
    <td>Full Python Class Path to Spelling Class</td>
    <td>programy.utils.spelling.checker.SpellingChecker</td>
    <td>None</td>
  </tr>

  <tr>
    <td>corpus</td>
    <td>Path to file containing spelling corpus</td>
    <td>$BOT_ROOT/spelling/corpus.txt</td>
    <td>None</td>
  </tr>

  <tr>
    <td>check_before</td>
    <td>Check spelling of sentence before asking question</td>
    <td>true</td>
    <td>false</td>
  </tr>

  <tr>
    <td>check_and_retry</td>
    <td>Only check spelling of sentence if question fails to get a response, then retry corrected sentence</td>
    <td>true</td>
    <td>false</td>
  </tr>

</table>