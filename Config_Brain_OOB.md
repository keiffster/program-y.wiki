# Brain Out of Band (OOB) Configuration

Out of Band processing requires a specific Python class for each oob tag that you use. This class will process the OOB command and carry out the neccassary commands on the client end.

```yaml
    oob:
      default:
        classname: programy.utils.oob.default.DefaultOutOfBandProcessor
      alarm:
        classname: programy.utils.oob.alarm.AlarmOutOfBandProcessor
      camera:
        classname: programy.utils.oob.camera.CameraOutOfBandProcessor
      clear:
        classname: programy.utils.oob.clear.ClearOutOfBandProcessor
      dial:
        classname: programy.utils.oob.dial.DialOutOfBandProcessor
      dialog:
        classname: programy.utils.oob.dialog.DialogOutOfBandProcessor
      email:
        classname: programy.utils.oob.email.EmailOutOfBandProcessor
      map:
        classname: programy.utils.oob.map.MapOutOfBandProcessor
      schedule:
        classname: programy.utils.oob.schedule.ScheduleOutOfBandProcessor
      search:
        classname: programy.utils.oob.search.SearchOutOfBandProcessor
      sms:
        classname: programy.utils.oob.sms.SMSOutOfBandProcessor
      url:
        classname: programy.utils.oob.url.URLOutOfBandProcessor
      wifi:
        classname: programy.utils.oob.wifi.WifiOutOfBandProcessor
```

WARNING: This is likely to be moved into a separate configuration file in a future release.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>classname</td>
    <td>Full Python class path to the Python OOB implementation for the tag</td>
    <td>programy.utils.oob.default.DefaultOutOfBandProcessor</td>
    <td>None</td>
  </tr>
</table>