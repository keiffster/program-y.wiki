# Brain Configuration Defaults

```yaml
    defaults:
      default-get: unknown
      default-property: unknown
      default-map: unknown
      learn-filename: y-bot-learnf.aiml
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>default-get</td>
     <td>If a get does not have a value, return default response</td>
   <td>Unknown</td>
    <td>Unknown</td>
  </tr>
  <tr>
    <td>default-property</td>
    <td>If a predicate does not have a value, return default response</td>
    <td>Unknown</td>
    <td>Unknown</td>
  </tr>
  <tr>
    <td>default-map</td>
    <td>If a map does not have a value, return default response</td>
    <td>Unknown</td>
    <td>Unknown</td>
  </tr>
  <tr>
    <td>learn-filename</td>
    <td>Full path of the file used to store all learnf tag output</td>
    <td>/tmp/learnf.aiml</td>
    <td>learnf.aiml</td>
  </tr>
</table>