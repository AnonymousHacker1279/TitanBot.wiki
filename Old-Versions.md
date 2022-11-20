# Old Versions
Over time, TitanBot has changed drastically as features are developed. These wiki pages
target the latest version available at the time. If you are using an older release, you
may find useful content here.

## Osmium Import Whitelist
### Applicable Versions: v2.3.0 and older
Starting with v2.4.0, the import whitelist for Osmium is handled via the management portal. 
For older releases, you must manually add imports to 
`Framework/Osmium/data/lists/import_whitelist.txt`. Each entry is separated by a newline.

## Module Management
### Applicable Versions: v2.2.1 and older
The management portal replaced all commands for configuring modules. The commands available were
`module_info` and `toggle_module_state`, which allowed getting information on modules and
associated commands, and toggling the state of a module.

To get information about a module, run `module_info [module]`. TitanBot will return an embed that looks 
similar to the following:
```text
Module System: Information - <module name>
Enabled/Disabled ✅/❎
Description: <module description>
Commands: [list of commands under module]
```
The `[module]` parameter should be a module ID. To list all available modules, their IDs, and status, run 
`module_info` without specifying a module. A default installation with all modules enabled will look like 
this:
```text
Module System: Information
Total Modules: 6
- Quotes Module (quotes): Enabled ✅
- Fun Module (fun): Enabled ✅
- Utility Module (utility): Enabled ✅
- Genius Module (genius): Enabled ✅
- Custom Commands Module (customCommands): Enabled ✅
- Moderator Module (moderator): Enabled ✅
```
The text within parenthesis is the module ID, which you should use to find specific module information.

To toggle the state of a module, run `toggle_module_state [module]`. Again, use the module ID here. If a 
module is enabled, it will be set to disabled, and vice versa. TitanBot will return an embed with the 
new module state. 

Not all modules be disabled via commands. Currently, the only module that cannot be disabled this way 
is the Moderator module. Attempting to toggle the module state on this module will return an error, 
"This module is force enabled and cannot be disabled via commands". Disabling the moderator module 
can make management operations difficult without direct access to the bot files. However, if for some 
reason you wished to disable it anyways, you can manually edit the `Modules.json` and set the `forceEnabled` 
key to `false`. If you wished, you could also force enable other modules this way.