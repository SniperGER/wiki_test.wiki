# Server Configuration
Each main server component has their own configuration file. This page lists all available configuration options and their default values.

If you're looking for individual service configuration files, see [[Service Configuration|ServerServiceConfiguration]].

## Web Services
> :information_source: The Web Services configuration file is located at `<path to Paradise.WebServices>\Paradise.Settings.WebServices.xml`.

Key | Type | Default | Description
--- | --- | --- | ---
EnableSSL | `boolean` | `false` | Controls the usage of SSL. See [HTTPS/SSL]() for instructions on how to set up SSL for your server.
SSLCertificateName | `string` | | Sets the friendly name of the SSL certificate to use. The friendly name must be unique or else the server will fail to start.
Hostname | `string` | `localhost` | Sets the hostname that Web Services are listening on. Can also be an IP address or FQDN.
WebServicePort | `int` | `8080` | Sets the port that Web Services are listening on. Allowed values are `1024`-`65535`.
WebServicePrefix | `string` | `UberStrike.DataCenter.WebService.CWS.` | The prefix used for web service names.
WebServiceSuffix | `string` | `Contract.svc` | The suffix used for web service names.
FileServerPort | `int` | `8081` | Sets the port that File Server listening on. Allowed values are `1024`-`65535`.
FileServerRoot | `string` | `wwwroot` | Sets the path of the File Server root directory, relative to `Paradise.WebServices.exe`
TCPCommPort | `int` | `8082` | Sets the port of the TCP socket listener used for multi-server communication (see [Setting up Multi-Server]()). Allowed values are `1024`-`65535`.
EncryptionInitVector | `string` | | Sets the IV for the Rijndael encryption.
EncryptionPassPhrase | `string` | | Sets the passphrase for the Rijndael encryption.
ServerPassPhrases | `string[]` | | List of passphrases per server ID. Each entry has an `Id` attribute uniquely identifying each Realtime server that is allowed to connect to this master server.

To enable encrypted Web Service traffic (apart from SSL), you need to fill out `EncryptionInitVector` and `EncryptionPassPhrase`. Please note that `EncryptionInitVector` must be exactly 16 characters long.

#### Example
```xml
<ParadiseServerSettings>
	<EnableSSL>false</EnableSSL>
	<SSLCertificateName></SSLCertificateName>

	<Hostname></Hostname>

	<WebServicePort>8080</WebServicePort>
	<WebServicePrefix>UberStrike.DataCenter.WebService.CWS.</WebServicePrefix>
	<WebServiceSuffix>Contract.svc</WebServiceSuffix>

	<FileServerPort>8081</FileServerPort>
	<FileServerRoot>wwwroot</FileServerRoot>

	<TCPCommPort>8082</TCPCommPort>
	
	<EncryptionInitVector>01234567889abcdef</EncryptionInitVector>
	<EncryptionPassPhrase>mysupersecretwebservicepassphrase</EncryptionPassPhrase>

	<ServerPassPhrases>
		<ServerPassPhrase Id="12345678-1234-abcd-1ab2-1234abcd5678">mysupersecretcommserverpassphrase</ServerPassPhrase>
		<ServerPassPhrase Id="87654321-4321-dcba-2ba1-8765dcba4321">mysupersecretgameserverpassphrase</ServerPassPhrase>
	</ServerPassPhrases>
</ParadiseServerSettings>
```