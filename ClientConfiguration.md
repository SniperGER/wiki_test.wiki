# Client Configuration
This is a list of available client options, which can be configured in `<path to UberStrike>\UberStrike_Data\Paradise.Settings.Client.xml`.  
You should only ever need to edit this config file if you intend to play on any server other than the official Paradise server(s).

**Key**                   | **Type**  | **Default**                                  | **Description**
---                       | ---       | ---                                          | ---
EnableDiscordRichPresence | `boolean` | `true`                                       | Toggles [[Discord Rich Presence|ClientDiscordRPC]] integration within UberStrike.
WebServiceBaseUrl         | `string`  | `https://paradise.festival.tf:5053/2.0/`     | The URL for the client to connect to the Web Services. If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port and the API Version (`2.0` for UberStrike 4.7.1, `1.0.1` or `1.0.2` for [[legacy versions|LegacySupport]])
WebServicePrefix          | `string`  | `UberStrike.DataCenter.WebService.CWS.`      |
WebServiceSuffix          | `string`  | `Contract.svc`                               |
ImagePath                 | `string`  | `https://paradise.festival.tf:5054/images/`  |
AutoUpdates               | `boolean` | `true`                                       |
UpdateChannel             | `string`  | `Stable`<sup>1</sup>                         |
UpdateUrl                 | `string`  | `https://paradise.festival.tf:5054/updates/` |

<details>
    <summary>
        <sup>[1]</sup>
        Allowed values for <i>UpdateChannel</i>
    </summary>
    <ul>
        <li><code>Stable</code></li>
        <li><code>Beta</code></li>
    </ul>
</details>
        