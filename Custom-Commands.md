# Custom Commands

For adding simple features, custom commands can be added from within your Discord server. 

## Table of Contents
- [Introduction](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#introduction)
- [Managing Custom Commands](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#managing-custom-commands)
- [Security](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#security)
- [Performance](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#performance)
- [The Custom Command Execution Process](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#the-custom-command-execution-process)
- [TBOsmiumLib Documentation](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#tbosmiumlib-documentation)

### Introduction
TitanBot allows users to add their own commands to expand the features available. Custom commands 
are written in JavaScript, meaning the addition of custom commands is reserved to advanced users. 

Most JavaScript language features can be used, along with some native Python extensions. This 
allows a wide range of customizability. I do say "most" JS features, because there are a few 
limitations (see [js2py](https://github.com/PiotrDabkowski/Js2Py)). Regardless, there are still 
plenty of options at hand. Full support for EMCAScript 5.1 exists, with the exception of the 
`with` statement and calling functions with more than 255 arguments (a limitation of js2py and Python).

*The library responsible for handling JS code and returning results to TitanBot is Osmium (my 
own library).*

Setting embed features like the title, description, image, etc., can be done by utilizing the 
`TBOsmiumLib` library. Osmium automatically injects this module into the top of all scripts, 
allowing it to always be accessed without manually importing it. Documentation for `TBOsmiumLib` 
can be found [here](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#tbosmiumlib-documentation).

Custom commands also support aliases and can accept arguments, like standard commands.

### Managing Custom Commands
#### Adding Commands
Adding a custom command is simple. Run the `$addCommand` (`$ac`) command inside your server. It 
requires three arguments. Make sure you surround these in quotes!

The syntax is as follows: `$addCommand "command_name" "command_alias" "wizard_only" "javascript_code" 
"description"`.

Wizard-only specifies commands that can only be executed by users with moderator access to the bot. 
It should be specified as a boolean: `True` or `False`.

The description parameter is self-explanatory. When bringing up command information, this is returned 
to the user.

It is important to properly escape any quotes used inside the `javascript_code` parameter. Otherwise, 
Discord may see it as the end of that argument and improperly handle the command (resulting in an 
argument error). Alternatively, you can upload a file with your message containing the code and omit 
the `javascript_code` parameter. This is especially useful when approaching the message character limit. 

Once a command is added (and security checks pass, see 
[Security](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#security)), it can 
be executed by running `$command_name` or `$command_alias`.

#### Removing Commands
*Note: This does NOT apply to standard commands which are included in TitanBot. Standard commands 
cannot be removed, but can be disabled via modules.*

Removing commands is as simple as adding them. Simply run `$removeCommand` (`$rc`). It only requires 
one argument -- the name of the command to be removed. **Do not pass the alias of the command, pass 
the full name.**

For example, to remove a command of `$testCommand`, you would run `$removeCommand "testCommand"`.

#### Getting Command Information
When commands are added, there are some bits of metadata stored alongside the code. Along with the 
description, the date, author, and code size are gathered. To see this information, simply run 
`$commandInfo` (`$ci`). The only argument required is the command name. **Do not pass the alias of 
the command, pass the full name.**

An embed will be generated containing the command name, description, alias, date added, a mention of 
the author, and the code size in bytes.

### Security
Multiple layers of security are provided with custom commands. HOWEVER, I cannot guarantee that the
execution of custom commands will be entirely safe. Managing custom commands requires "Wizard" access,
so only moderators have the ability to create them (anyone can execute, unless they are explicitly banned 
via the "revoke command access" or "revoke module access" command). If you do not trust your "Wizards" to 
not attempt in uploading malware, disable the module.

It is also important to understand that **none of the libraries in the custom command pipeline provide 
a sandbox**. The output of `js2py` is executed natively. 

TitanBot (and its helper library, Osmium) currently employ three security methods for vetting code and 
preventing the execution of unsafe code.

#### Import Banning
`js2py` allows the importing of Python modules into JavaScript. Osmium will scan for any usages of 
`pyimport <module>`. If a module is found that is not in the whitelist, an exception is thrown, and 
an error is returned. The whitelist can be configured by adding a new entry to 
`Framework/Osmium/data/lists/import_whitelist.txt`. By default, the following packages are whitelisted:
- `requests`
- `json`
- `datetime`
- `string`

*Of course, you can remove any defaults if you wish.*

Attempting to execute code with a non-whitelisted import will return an error similar to the following:
```text
Failed to Execute Custom Command
An error occurred while executing the custom command.
OSMIUM_ERROR: Illegal import detected. Offending import: os
```

Import banning is built into Osmium. Before a block of code is converted to JS, it will be scanned for
illegal imports. That means import scanning will **always** happen before a command is executed.

#### Execution Watchdog
Osmium creates a new process for executing code. This is done via the `multiprocessing` module. Once the 
process is launched, it is immediately requested to "join" the main thread again. A timeout period is set 
on this request. Once the timeout period expires, if the code is still running, it is terminated and an 
error is returned to the user stating the execution took too long.

The timeout period can be configured via the `CUSTOM_COMMANDS_MAX_EXECUTION_TIME` key in your `.env` file. 
The timeout is measured in seconds. If you want to enforce small and quick commands, set a maximum execution 
time of around 10-15 seconds. Larger commands may require more time.

Generally, you should set a small time when possible. A lower time limits the potential of code running that 
is designed to hang the process. For example, the following code would not likely be determined to be malicious. 
But, it is designed to run for a significant period of time with no output. 
```javascript
var number;
for (var i = 0; i < 50000000; i++) {
  number = i;
}
```

With a sane timeout value set to around 15 seconds, Osmium would terminate the process and return an error. 
Such an error would appear like so:
```text
Failed to Execute Custom Command
An error occurred while executing the custom command.
OSMIUM_ERROR: Watchdog terminated execution because it took too much time. The maximum execution time is 15 seconds.
```

Like import banning, the watchdog will **always** activate. Import banning runs *before* a command is executed. 
The execution watchdog runs *alongside* a command being executed.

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
an error message. The example below was generated using a JS sample from 
[here](https://github.com/HynekPetrak/javascript-malware-collection).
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

### Performance
Custom commands are significantly slower than standard commands. The process is quite complex for executing 
them. TitanBot only has one built-in method for improving performance: code minimization. This reduces the 
size and makes it faster to parse. There are other ways to improve the performance of your commands though. 
Generally, this is what you should be doing for any code you run.
- Keep it short and simple. Obviously, the more code you have to run, the longer it takes to execute. So, if 
possible, you shouldn't write long commands.
- Avoid lots of comparisons and minimize loops. `if`'s and `else`'s take time, and loops extend execution time.
- Minimize external requests. Talking to external APIs can take a while. When a request is made, the execution 
halts until a response is received. So, the less of these you have, the faster it runs.
- Caching. If you need to reference a value multiple times, store it in a variable. A good example is repetitively 
calling getter functions. Get the value once and put it in a variable.
- Avoid lots of math. Math takes time to execute, and where possible you should simplify expressions.

There's definitely a lot more to this. Code optimization is a wide topic and I couldn't explain it all here.

### The Custom Command Execution Process
The process for executing custom commands is quite a long one. So, let's start at the very beginning.

First, we need to add a command.

A user requests to add a command via `$addCommand`. Before any files are opened or code is executed, TitanBot 
generates a `SHA-256` hash that represents the code. The original code and its hash are sent to a handler 
that makes VirusTotal API requests. Once a result is received from VT, there are two possible execution paths: 
- The code is considered malicious. No code is saved or executed, and an error is returned to the user.
- The code is considered safe.

If the latter execution path was taken, the bot minimizes the code to save space and improve performance. It 
saves the command to disk. Alongside the code itself, some metadata is stored. This metadata consists of the 
command alias, whether or not the command is wizard only, and some basic information like the date added, 
author, and file size in bytes. The additional basic information is only retained for 
[getting command information](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#getting-command-information).

After this point, we now have a custom command that is ready to execute. Now let's run it.

Technically, our command is not registered and is unknown to TitanBot. So our first step is to wait and listen 
to the "Command Not Found" event. In this event, TitanBot checks for a file existing by the command name used. 
If it doesn't exist, it checks the metadata file for aliases. Now we have two execution paths again:
- A command file was found by name or alias.
- No commands were found.

If no commands were found, TitanBot returns the regular "Command Not Found" error to the user. If a command was 
found, user permissions are checked to see if the user is allowed to execute the command. This opens another two 
execution paths: 
- Insufficient permissions exist for the user.
- Sufficient permissions exist for the user.

In the case of insufficient permissions existing, the standard error message is sent:
```text
Cannot use this command
You do not have access to use this command.
```

Otherwise, TitanBot sends the contents to a handler known as `OsmiumInterconnect`. The interconnect passes the code to 
Osmium and waits for a response. 

Osmium will start by scanning imports. Any line containing `pyimport <module>` is checked against a whitelist of 
allowed modules. If a module is *not* in the whitelist, an error is returned and the code will not execute. When 
all of the imports are scanned, and all are safe, Osmium moves to the injection stage. 

The injection stage is simple. Osmium prepends a few lines to the beginning of the code. The injected lines look 
like this:
```javascript
pyimport TBOsmiumLib;
TBOsmiumLib.__purge_embed_dict__();
TBOsmiumLib.__purge_arguments_dict__();
TBOsmiumLib.PASSED_ARGUMENTS = <passed arguments>
```
This makes `TBOsmiumLib` accessible in every script without having to manually import it. Additionally, it wipes 
the internal dictionaries. This is a cleanup from previous commands. Then, it saves the arguments that were passed 
by the user.

Osmium also appends a line to the end of the code.
```javascript
var __OSMIUM_INTERNAL_RETURN__ = TBOsmiumLib.EMBED_FEATURES;
```
By itself, it does nothing. However, it will cause `js2py` to return the embed dictionary, which is used to generate 
the embed.

After the injection process, Osmium prepares to execute the code. It uses `multiprocessing` to launch a new process.
The new process begins executing the code via `js2py.eval_js()`. Meanwhile, Osmium begins timing the process. Now, 
three execution paths open:
- Too much time passes and Osmium terminates the thread (See: 
[Execution Watchdog](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#execution-watchdog)).
- The code encounters an error (invalid syntax, etc.).
- The code executes successfully.

If the code encountered an error, it is returned to the user. For example:
```text
OSMIUM_ERROR: Failed to execute code. Reason:
SyntaxError: Line 6: Unexpected identifier
```
*Do note, that the line numbers may not correspond exactly with the code you entered. Remember that extra four lines are 
injected into the beginning of your code.*

If it executes successfully, the result is returned to the interconnect. From there, an embed is generated using the result 
dictionary. The generated embed is finally returned to TitanBot, where it is sent.

# TBOsmiumLib Documentation

TBOsmiumLib is the utility Osmium uses for interfacing with TitanBot. All embed features must be set through this library. 
TBOL also provides helper functions for simplifying some tasks.

**The documentation is currently targeted at version v1.1.0.**

### Embed Functions

#### set_embed_title
*Arguments: `title: str`*  
*Return Type: `str`*  
**Description:** Set the embed title to the value given in the `title` argument. The return is the title.

#### get_embed_title
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the currently set embed title.

#### set_embed_description
*Arguments: `description: str`*  
*Return Type: `str`*  
**Description:** Set the embed description to the value given in the `description` argument. The return is the description.

#### get_embed_description
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the currently set embed description.

#### set_embed_image
*Arguments: `image_url: str`*  
*Return Type: `str`*  
**Description:** Set the embed image to the URL given in the `image_url` argument. When entering an image URL, Discord may 
try to render the image in chat. If you are surrounding the URL with chevrons (`<>`), they will be stripped because this 
function internally calls 
[`strip_chevrons_from_url(image_url)`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#strip_chevrons_from_url). 
The return is the stripped image URL.

#### get_embed_image
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the currently set embed image URL.

#### set_embed_footer
*Arguments: `footer: str`*  
*Return Type: `str`*  
**Description:** Set the embed footer to the value given in the `footer` argument. The return is the footer.

#### get_embed_footer
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the currently set embed footer.

#### set_embed_color
*Arguments: `decimal_code: int`*  
*Return Type: `int`*  
**Description:** Set the embed color to the value given in the `decimal_code` argument. The return is the decimal 
code. The input must be in decimal form (Discord embeds are generated with decimal). If your input is hexadecimal 
or RGB, you should convert it to decimal using 
[`hex_to_decimal(hex_code)`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#hex_to_decimal) 
or 
[`rgb_to_decimal(r, g, b)`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#rgb_to_decimal).

#### get_embed_color
*Arguments: None*  
*Return Type: `int`*  
**Description:** Get the currently set embed color (in decimal format).

#### set_embed_thumbnail
*Arguments: `image_url: str`*  
*Return Type: `str`*  
**Description:** Set the embed thumbnail to the URL given in the `image_url` argument. When entering an image URL, Discord 
may try to render the image in chat. If you are surrounding the URL with chevrons (`<>`), they will be stripped because this 
function internally calls 
[`strip_chevrons_from_url(image_url)`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#strip_chevrons_from_url). 
The return is the stripped image URL.

#### get_embed_thumbnail
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the currently set embed thumbnail URL.

#### set_embed_author
*Arguments: `author_name: str, author_url: str = "", image_url: str = ""`*  
*Return Type: `dict[str, str, str]`*  
**Description:** Set the embed author to the information given in the arguments. Only `author_name` is required. `author_url` 
turns the author entry in the embed to a hyperlink. `image_url` sets the image next to the author name. When entering URLs, 
Discord may try to render an embed in chat. If you are surrounding the URL with chevrons (`<>`), they will be stripped because 
this function internally calls 
[`strip_chevrons_from_url(url)`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#strip_chevrons_from_url). 
The return is a `dict` containing the author name, stripped author URL, and stripped image URL.

#### get_embed_author
*Arguments: None*  
*Return Type: `dict[str, str, str]`*  
**Description:** Get the currently set embed author. The returned `dict` contains the author name, URL, and image URL. The URLs
may not be set -- represented by an empty string, `""`. Therefore, you should check for empty strings when working with the return.

#### add_embed_field
*Arguments: `name: str, value: str, inline: bool = True`*  
*Return Type: `tuple[str, str, bool]`*  
**Description:** Add a new field to the embed with a name of `name` and a value of `value`. Specifying `inline` is optional; it will 
default to `True` if left unset. The return is a `tuple` containing the name, value, and inline boolean.

#### remove_embed_field
*Arguments: `name: str`*  
*Return Type: None*  
**Description:** Remove a field from the embed with a name of `name`.

#### get_embed_field_count
*Arguments: None*  
*Return Type: `int`*  
**Description:** Get the number of embed fields present.

#### get_arguments
*Arguments: None*  
*Return Type: `list`*  
**Description:** Get a list of all arguments passed to the command. You should access specific arguments by index. For example:
```javascript
var arguments = TBOsmiumLib.get_arguments()
argument0 = arguments[0]
argument1 = arguments[1]
...
```

### Helper Functions

#### get_version
*Arguments: None*  
*Return Type: `str`*  
**Description:** Get the version of TBOsmiumLib. An example response might look like `v1.0.0`.

#### strip_chevrons_from_url
*Arguments: `url: str`*  
*Return Type: `str`*  
**Description:** Strip chevrons from a `url`. `<` are stripped from the left side of the string using `lstrip('<')` and `>` are 
stripped from the right side of the string using `rstrip('>')`. This is particularly useful when accepting URLs from users as 
they may surround it with chevrons to prevent Discord from generating an embed with the content. The return is the stripped URL.

#### hex_to_decimal
*Arguments: `hex_code: str`*  
*Return Type: `int`*  
**Description:** Convert a hexadecimal code to a decimal. If a `#` is present on the left side of the string, it will be stripped.

#### rgb_to_decimal
*Arguments: `r: int, g: int: b: int`*  
*Return Type: `int`*  
**Description:** Convert an RGB color to a decimal. The RGB range is `(255, 255, 255)`. 

### Internal Functions and Variables

Internal functions ***should not*** be called from within scripts. Osmium injects functions into the beginning of scripts to 
clear data from previous calls. All internal functions are surrounded with double underscores and all internal variables are 
uppercase. If you decide to call these anyways, I hope you know what you're doing!

Documentation for these exist primarily for reference purposes.

#### \_\_purge_embed_dict\_\_
*Arguments: None*  
*Return Type: None*  
**Description:** Purge and reset the [embed dictionary](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#embed_features).

#### \_\_purge_arguments_list\_\_
*Arguments: None*  
*Return Type: None*  
**Description:** Purge and reset the [argument list](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#passed_arguments).

#### EMBED_FEATURES
*Variable: `dict`*  
**Description:** Contains information for an embed to be generated. It is always returned at the end of a script as Osmium injects a 
return function. It is modified when running any 
[embed functions](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#embed-functions), **You should definitely not 
be touching this.** Use the appropriate embed function instead! Damaging the structure of this variable can cause strange and 
unexpected crashes as the interconnect tries to read it!

The format of the dictionary is as follows:
```text
"title": "",
"description": "",
"image_url": "",
"footer": "",
"color": 0,
"thumbnail_url": "",
"author": {
	"name": "",
	"url": "",
	"image_url": ""
},
"fields": {
	"count": 0,
	"entries": {}
}
```

#### PASSED_ARGUMENTS
*Variable: `list`*  
**Description:** Contains arguments that were passed to the command. The arguments are provided in the order they are received -- 
a command of `$command "arg1" "arg2" "arg3"` will have an arguments list of `["arg1", "arg2", "arg3"]`. You should access 
arguments with [`get_arguments()`](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands#get_arguments).