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

* **classname** - Each oob has a name which maps to a Out of Bound (OOB) node, the only attribute require is then the name of the Python class that it maps to.

