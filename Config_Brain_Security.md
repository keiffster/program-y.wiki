# Brain Security Configuration

```yaml
   security:
        authentication:
            classname: programy.utils.security.authenticate.passthrough.BasicPassThroughAuthenticationService
            denied_srai: AUTHENTICATION_FAILED
            denied_text: Access denied
        authorisation:
            classname: programy.utils.security.authorise.usergroupsauthorisor.BasicUserGroupAuthorisationService
            denied_srai: AUTHORISATION_FAILED
            denied_text: You are not authorised to ask that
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
    <td>Defines the full python path of the class to loaded which implements the base class 'Authenticator'</td>
    <td>programy.utils.security.authenticate.passthrough.BasicPassThroughAuthenticationService</td>
    <td>None</td>
  </tr>
  <tr>
    <td>denied_srai</td>
    <td>If authentication fails, then the interpreter excutes the grammar defined in this setting as an SRAI operation. Your aiml files should contain this as a category pattern with appropraite text showing access denied</td>
    <td>AUTHENTICATION_FAILED</td>
    <td>None</td>
  </tr>
  <tr>
    <td>denied_text</td>
    <td>Rather the specify an SRAI element, specifying this instead results in just the actual text being returned without any further processing</td>
    <td>Access Denied</td>
    <td>None</td>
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
    <td>Defines the full python path of the class to loaded which implements the base class 'Authorisor'</td>
    <td>programy.utils.security.authorise.usergroupsauthorisor.BasicUserGroupAuthorisationService</td>
    <td>None</td>
  </tr>
  <tr>
    <td>denied_srai</td>
    <td>If authorisation fails, then the interpreter excutes the grammar defined in this setting as an SRAI operation. Your aiml files should contain this as a category pattern with appropraite text showing access denied</td>
    <td>AUTHORISATION_FAILED </td>
    <td>None</td>
  </tr>
  <tr>
    <td>denied_text</td>
    <td>Rather the specify an SRAI element, specifying this instead results in just the actual text being returned without any further processing</td>
    <td>Access Denied</td>
    <td>None</td>
  </tr>
  <tr>
    <td>usergroups</td>
    <td>Full path to a Yaml configuration file containing users, groups and roles to use with the authorisation service</td>
    <td>$BOT_ROOT/config/roles.yaml</td>
    <td>None</td>
  </tr>
</table>