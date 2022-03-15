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

It is also important to understand that **none of the libraries in the custom command pipeline provide 
a sandbox**. The output of `js2py` is executed natively. 

TitanBot (and its helper library, Osmium) currently employ two security methods for vetting code and 
preventing the execution of unsafe code.

#### Import Banning
`js2py` allows the importing of Python modules into JavaScript. The backend library for handling JS code
for TitanBot, Osmium, will scan for any usages of `pyimport <module>`. If a module is found that is not
in the whitelist, an exception is thrown, and an error is returned. The whitelist can be configured by 
adding a new entry to `Framework/Osmium/data/lists/import_whitelist.txt`. By default, the following 
packages are whitelisted:
- `requests`
- `json`
- `datetime`
- `string`

*Of course, you can remove any defaults if you wish.*

Import banning is built into Osmium. Before a block of code is converted to JS, it will be scanned for
illegal imports. That means import scanning will **always** happen before a command is executed.

#### VirusTotal Code Scanning
TitanBot scans all custom commands for malware using [VirusTotal](https://virustotal.com). **If any AV 
engines report the code as malicious or suspicious, the code is considered <u>infected</u>.**

The scan occurs at the creation of a new command. Once a user submits a new command, TitanBot will start 
by generating a `SHA-256` hash to represent the code. To save time, TitanBot asks VirusTotal if a file
with that hash already exists. If it does, and it is deemed safe, then the code is saved and stored. 
**This whole process usually takes less than five seconds.** A message will be sent initially to inform 
that a scan is taking place, but will be quickly updated to display the success message.

If an existing file is not found in VT's database, a new scan will be initiated and TitanBot will upload
the file contents to be scanned. **This can take a significant amount of time, in the realm of 3-5 minutes 
depending on the complexity of the code.** As mentioned above, a message *will* be sent to inform the user 
that a scan is taking place and that the command is unavailable at the time.

In the event that submitted code is deemed infected, TitanBot will refuse to save the command and will return 
an error message along the lines of this:
```text
Refusing to Add Custom Command: Malware Detected
A malware scan via VirusTotal determined the submitted code to be malicious.
Malware Name: <VT provided malware name>
SHA-256 Hash: <code SHA-256 hash>

The scan result can be found below:
https://www.virustotal.com/gui/file/<code SHA-256 hash>
Think something is wrong? Please contact an administrator.
```
An example response can be found below. This was generated using a JS sample from 
[here.](https://github.com/HynekPetrak/javascript-malware-collection)
```text
Refusing to Add Custom Command: Malware Detected
A malware scan via VirusTotal determined the submitted code to be malicious.
Malware Name: trojan.nemucod/cryxos
SHA-256 Hash: 6beb63cb67e8c8451cf2f66d5a5ba174463ae61167df25796b259b9e8ca85bc7

The scan result can be found below:
https://www.virustotal.com/gui/file/6beb63cb67e8c8451cf2f66d5a5ba174463ae61167df25796b259b9e8ca85bc7
Think something is wrong? Please contact an administrator.
```

VT code scanning is not part of the Osmium execution library; it is handled upon the creation of a new command. 
That means a scan will only occur **once** for a particular block of code. The execution performance of custom 
commands will not be impacted by scans, only import banning.

Although a full code scan only occurs once, the command data will only change in the following circumstances:
- It is overwritten by adding a new command of the same name (which will trigger another code scan)
- It is modified by an external program (which will NOT trigger another code scan)

Therefore, you should take caution when editing the command data manually, especially if another party is 
modifying the code.