# XMPP Client Configuration

```yaml
xmpp:
  server: talk.google.com
  port: 5222
  xep_0030: true
  xep_0004: true
  xep_0060: true
  xep_0199: true
```

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>server</td>
    <td>DNS name or ipaddress of the XMPP server to connect to</td>
    <td>talk.google.com</td>
    <td></td>
  </tr>
  <tr>
    <td>port</td>
    <td>Server port hosting the XMPP protocol</td>
    <td>5222</td>
    <td>5222</td>
  </tr>
  <tr>
    <td>xep_0030</td>
    <td>Enable XMPP Extension xep_0030 - Service Discovery</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
  <tr>
    <td>xep_0004</td>
    <td>Enable XMPP Extension xep_0004 - Data Forms</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
  <tr>
    <td>xep_0060</td>
    <td>Enable XMPP Extension xep_0060 - Publish-Subscribe</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
  <tr>
    <td>xep_0199</td>
    <td>Enable XMPP Extension xep_0199 - XMPP Ping</td>
    <td>[True|False]</td>
    <td>True</td>
  </tr>
</table>