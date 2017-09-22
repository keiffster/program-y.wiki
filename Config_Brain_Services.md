# Brain Service Configuration
Programy provides the ability to define a number of services which can then be called from the 'sraix' tag. Each service is expected to be a basic REST API. The original AIML spec required the various configuration parameters to be embedded into the sraix tags, but this made changing them in multiple places difficult and error prone. 

The configuration has therefore been extracted into the config file, and all that is required in the 'sraix' tag is to define the service name.

```yaml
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
    <td>Name of the Python class to dynamically load. See defining your own services for more info on the interface needed.</td>
    <td>programy.utils.services.rest.GenericRESTService</td>
    <td>Specific to service</td>
  </tr>
  <tr>
    <td>method</td>
    <td>REST method to use for the call. This is either GET or POST</td>
    <td>[GET|POST]</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>host</td>
    <td>FQDN or IP address of the host to call</td>
    <td>http://www.pandorabots.com/pandora/talk-xml</td>
    <td>Specific to service</td>
  </tr>
  <tr>
    <td>url</td>
    <td>Additional URL component of the call</td>
    <td>/API/v1.0/query</td>
    <td>Specific to service</td>
  </tr>
</table>