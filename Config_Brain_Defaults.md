# Brain Configuration Defaults

```yaml
    defaults:
      default-get: unknown
      default-property: unknown
      default-map: unknown
      learnf-path: $BOT_ROOT/aiml/learnf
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
    <td>learnf-path</td>
    <td>Full path of the directory used to store learnf user specific files</td>
    <td>$BOT_ROOT/aiml/learnf</td>
    <td>/tmp/learnf</td>
  </tr>
</table>