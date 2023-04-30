# Client Configuration
This is a list of available client options, which can be configured in `<path to UberStrike>\UberStrike_Data\Paradise.Settings.Client.xml`.  
You should only ever need to edit this config file if you intend to play on any server other than the official Paradise server(s).

**Key**                   | **Type**  | **Default**                                  |
------------------------- | --------- | -------------------------------------------- |
EnableDiscordRichPresence | `boolean` | `true`                                       |
WebServiceBaseUrl         | `string`  | `https://paradise.festival.tf:5053/2.0/`     |
WebServicePrefix          | `string`  | `UberStrike.DataCenter.WebService.CWS.`      |
WebServiceSuffix          | `string`  | `Contract.svc`                               |
ImagePath                 | `string`  | `https://paradise.festival.tf:5054/images/`  |
AutoUpdates               | `boolean` | `true`                                       |
UpdateChannel             | `string`  | `Stable`<sup>1</sup> |
UpdateUrl                 | `string`  | `https://paradise.festival.tf:5054/updates/` |

<details>
    <summary>
        <sup>[1]</sup>
        Allowed values for <i>UpdateChannel</i>
    </summary>
    <ul>
        <li>`Stable`</li>
        <li>`Beta`</li>
    </ul>
</details>
        