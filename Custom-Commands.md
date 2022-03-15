# Custom Commands

For adding simple features, custom commands can be added from within your Discord server. 
These are written in JavaScript. TitanBot uses the `js2py` library for converting JS into
Python. This generated Python code is executed, and the result is returned for TitanBot to
use.

### Security
Multiple layers of security are provided with custom commands. HOWEVER, I cannot guarantee that the
execution of custom commands will be entirely safe. Adding custom commands requires "Wizard" access,
so only moderators have the ability to create them (anyone can execute). If you do not trust
your "Wizards" to not attempt in uploading malware, disable the module.

#### Import Banning
All module imports are blocked except specifically whitelisted modules, which can be configured
by adding a new entry to `Framework/Osmium/data/lists/import_whitelist.txt`. By default, the following packages are whitelisted:
- `requests`
- `json`
- `datetime`
- `string`

Of course, you can remove any defaults if you wish.

#### VirusTotal Code Scanning
Before saving custom commands, the block of code is hashed using `SHA-256` and checked against existing
entries in the VT database. If it is known to be malicious, TitanBot refuses to add the command and 
will display a message along these lines:
```text
Refusing to Add Custom Command: Malware Detected
A malware scan via VirusTotal determined the submitted code to be malicious.
Malware Name: trojan.nemucod/cryxos
SHA-256 Hash: 6beb63cb67e8c8451cf2f66d5a5ba174463ae61167df25796b259b9e8ca85bc7

The scan result can be found below:
https://www.virustotal.com/gui/file/6beb63cb67e8c8451cf2f66d5a5ba174463ae61167df25796b259b9e8ca85bc7
Think something is wrong? Please contact an administrator.
```
If an existing scan is not found on VT from the generated hash, it will upload the code and start a new scan.
Do note, that this can take a *significant* period of time, upwards of 3-5 minutes. If a new scan
is required, TitanBot will post a message informing the user that a scan is pending and the message
will update once complete.