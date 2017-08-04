# Brain Security Configuration

```
   security:
        authentication:
            classname: programy.utils.security.authenticate.passthrough.BasicPassThroughAuthenticationService
            denied_srai: AUTHENTICATION_FAILED
        authorisation:
            classname: programy.utils.security.authorise.usergroupsauthorisor.BasicUserGroupAuthorisationService
            denied_srai: AUTHORISATION_FAILED
            usergroups: $BOT_ROOT/config/roles.yaml
```
## Authentication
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
    <td>denied_srai</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Authorisation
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
    <td>denied_srai</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>usergroups</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>