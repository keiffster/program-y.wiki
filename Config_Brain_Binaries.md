# Brain Configuration Binary File Settings

```
    binaries:
      save_binary: false
      load_binary: false
      binary_filename: /tmp/y-bot.brain
      load_aiml_on_binary_fail: false
      dump_to_file: /tmp/braintree.txt
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>save_binary</td>
    <td>Save the binary version of the brain to a file for later loading. This is significantly speeds up brain loading as no parsing is required. Useful in production once brain development is complete, but care must be taken if you enable learnf capabilities as these will not be picked up on bot restart</td>
    <td>[True|False]</td>
    <td>False</td>
  </tr>
  <tr>
    <td>load_binary</td>
    <td>Load a previously saved binary version of the brain. Useful in production once brain development is complete, but care must be taken if you enable learnf capabilities as these will not be picked up on bot restart</td>
    <td>[True|False]</td>
    <td>False</td>
  </tr>
  <tr>
    <td>binary_filename</td>
    <td>Name of the binary file to save to and load from.</td>
    <td>$BOT/brains/production.brain</td>
    <td>None</td>
  </tr>
  <tr>
    <td>load_aiml_on_binary_fail</td>
    <td>If the brain fails to load, e.g file is missing or corrupt, this setting directs the bot to fall back to loading the raw AIML files from using the settings in the file section</td>
    <td>[True|False]</td>
    <td>False</td>
  </tr>
  <tr>
    <td>dump_to_file</td>
    <td>Path to wwrite a textual representation of the parse tree. Once the raw AIML file has been loaded, this setting directs the bot whether to dumpt he entire parse tree to a text file. This shows the full structure of the internal representation of the brain and is useful for debugging purposes. See [./The-Brain-Tree](The Brain Tree) for more information.</td>
    <td>/tmp/braintree.txt</td>
    <td>None</td>
  </tr>
</table>