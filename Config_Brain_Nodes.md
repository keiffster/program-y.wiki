Brain Configuration Node Definitions

```yaml
    nodes:
      pattern_nodes: $BOT_ROOT/config/pattern_nodes.conf
      template_nodes: $BOT_ROOT/config/template_nodes.conf
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>pattern_nodes</td>
    <td>The full path to the configuration file which contains the mapping of pattern node name to python classes for all pattern nodes</td>
    <td>$BOT_ROOT/config/pattern_nodes.conf</td>
    <td>None - Internal mapping file used instead</td>
  </tr>
  <tr>
    <td>template_nodes</td>
    <td>The full path to the configuration file which contains the mapping of template node names to python classes for all templates nodes</td>
   <td>$BOT_ROOT/config/template_nodes.conf</td>
    <td>None - Internal mapping file used instead</td>
  </tr>
</table>