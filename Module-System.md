# Module System
The modular nature of TitanBot allows users to select their own set of features in a server. For example, 
if one wished to disable the entirety of the *Quotes* module, they could modify the module configuration 
to prevent the execution of any commands under that module.

TitanBot currently has seven modules. Those are:
- Quotes
- User Configuration
- Fun
- Utility
- Genius
- Custom Commands
- Moderator

Any user with "Wizard" level access may modify the module configuration. 

## Modifying the Module Configuration
There are only two module-related commands, `$moduleInfo` and `$toggleModuleState`. These allow getting 
information on modules and associated commands and toggling the state of a module.

### Module Information
To get information about a module, run `$moduleInfo [module]`. TitanBot will return an embed that looks 
similar to the following:
```text
Module System: Information - <module name>
Enabled/Disabled ✅/❎
Description: <module description>
Commands: [list of commands under module]
```
The `[module]` parameter should be a module ID. To list all available modules, their IDs, and status, run 
`$moduleInfo` without specifying a module. A default installation with all modules enabled will look like 
this:
```text
Module System: Information
Total Modules: 7
- Quotes Module (quotes): Enabled ✅
- User Configuration Module (userConfig): Enabled ✅
- Fun Module (fun): Enabled ✅
- Utility Module (utility): Enabled ✅
- Genius Module (genius): Enabled ✅
- Custom Commands Module (customCommands): Enabled ✅
- Moderator Module (moderator): Enabled ✅
```
The text within parenthesis is the module ID, which you should use to find specific module information.

### Toggling Module States
To toggle the state of a module, run `$toggleModuleState [module]`. Again, use the module ID here. If a 
module is enabled, it will be set to disabled, and vice versa. TitanBot will return an embed with the 
new module state. 

#### Force Enabled Modules
Not all modules be disabled via commands. Currently, the only module that cannot be disabled this way 
is the Moderator module. Attempting to toggle the module state on this module will return an error, 
"This module is force enabled, and cannot be disabled via commands". Disabling the moderator module 
can make management operations difficult without direct access to the bot files. However, if for some 
reason you wished to disable it anyways, you can manually edit the `Modules.json` and set the `forceEnabled` 
key to `false`. If you wished, you can also force enable other modules this way.

## Modules
You can find information for each module below.

### Quotes
*Force Enabled: False*  
*ID: quotes*  
*Commands: ['addQuote', 'quote', 'removeQuote', 'noQuote', 'totalQuotes']*  
**Description:** The quote system allows users to add quotes to a user.

### User Configuration
*Force Enabled: False*  
*ID: userConfig*  
*Commands: ['togglePings']*  
**Description:** The user configuration system allows users to toggle specific functions in bot actions, 
such as being pinged in responses.

***Note: This module and the related command are currently unused and do not have any functionality 
whatsoever.*** `togglePings` is an artifact from Legacy TitanBot, where embeds were not used for responses. 
Specifically, when searching for quotes, TitanBot would ping the author when returning a result. This is 
no longer necessary as embeds do not ping users. It may be removed at any time in the future.

### Fun
*Force Enabled: False*  
*ID: fun*  
*Commands: ['stab', 'spotify']*  
**Description:** The 'Fun' system simply allows users to mess with each other.

### Utility
*Force Enabled: False*  
*ID: utility*  
*Commands: ['about', 'age', 'flipCoin', 'rollDie', 'status', 'totalUsers', 'ping']*  
**Description:** The utility system provides useful tools and functionalities.

### Genius
*Force Enabled: False*  
*ID: genius*  
*Commands: ['searchSongs', 'getLyricsByURL', 'getLyricsByID']*  
**Description:** The Genius system allows you to interact with the Genius music API.

### Custom Commands
*Force Enabled: False*  
*ID: customCommands*  
*Commands: ['addCommand', 'removeCommand', 'commandInfo']*  
**Description:** The Custom Commands system allows you to expand the power of TitanBot by implementing 
your own features on-the-fly without modifying bot code.

### Moderator
*Force Enabled: True*  
*ID: moderator*  
*Commands: ['revokeCommandAccess', 'viewRevokedCommands', 'revokeModuleAccess', 'viewRevokedModules']*  
**Description:** The moderator system provides management commands to users with adequate permissions.