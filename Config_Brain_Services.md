# Brain Service Configuration

```
  brain:
    services:
        REST:
            classname: programy.utils.services.rest.GenericRESTService
            method: GET
            host: 0.0.0.0
        Pannous:
            classname: programy.utils.services.pannous.PannousService
            url: http://weannie.pannous.com/api
        Pandora:
            classname: programy.utils.services.pandora.PandoraService
            url: http://www.pandorabots.com/pandora/talk-xml
        Wikipedia:
            classname: programy.utils.services.wikipediaservice.WikipediaService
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
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>method</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>host</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>url</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>