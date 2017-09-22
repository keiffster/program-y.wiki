# Brain Configuration Overrides

```yaml
  brain:
    overrides:
      allow_system_aiml: true
      allow_learn_aiml: true
      allow_learnf_aiml: true
```

<table>
  <tr width="200px">
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>allow_system_aiml</td>
    <td>Allow the use of the 'system' tag, which can provide access to the underlying operating system</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
  <tr>
    <td>allow_learn_aiml</td>
    <td>Allow the use of the 'learn' tag, which can allow the bot to learn new facts</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
  <tr>
    <td>allow_learnf_aiml</td>
    <td>Allow the use of the 'learnf', which allows the bot to learn, but also for those learns to be written to the file system and therefore persist bot restart.</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
</table>