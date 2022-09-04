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

Any user with administrator level access may modify the module configuration. 

## Modifying the Module Configuration
There are only two module-related commands, `module_info` and `toggle_module_state`. These allow getting 
information on modules and associated commands and toggling the state of a module.

### Module Information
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

### Toggling Module States
To toggle the state of a module, run `toggle_module_state [module]`. Again, use the module ID here. If a 
module is enabled, it will be set to disabled, and vice versa. TitanBot will return an embed with the 
new module state. 

#### Force Enabled Modules
Not all modules be disabled via commands. Currently, the only module that cannot be disabled this way 
is the Moderator module. Attempting to toggle the module state on this module will return an error, 
"This module is force enabled and cannot be disabled via commands". Disabling the moderator module 
can make management operations difficult without direct access to the bot files. However, if for some 
reason you wished to disable it anyways, you can manually edit the `Modules.json` and set the `forceEnabled` 
key to `false`. If you wished, you could also force enable other modules this way.

## Modules
You can find information for each module below.

### Quotes
*Force Enabled: False*  
*ID: quotes*  
*Commands: [ "quote", "add_quote", "remove_quote", "total_quotes", "search_quotes_author", "search_quotes_text" ]*  
**Description:** The quote system allows users to remember the silly stuff they say.

### Fun
*Force Enabled: False*  
*ID: fun*  
*Commands: ['stab', 'spotify']*  
**Description:** The 'Fun' system simply allows users to mess with each other.

### Utility
*Force Enabled: False*  
*ID: utility*  
*Commands: [ "about", "age", "flip_coin", "roll_die", "status", "total_users", "ping" ]*  
**Description:** The utility system provides useful tools and functionalities.

### Genius
*Force Enabled: False*  
*ID: genius*  
*Commands: [ "search_songs", "get_lyrics_by_url", "get_lyrics_by_id" ]*  
**Description:** The Genius system allows you to interact with the Genius music API.

### Custom Commands
*Force Enabled: False*  
*ID: customCommands*  
*Commands: [ "custom_command", "add_command", "remove_command", "command_info" ]*  
**Description:** The Custom Commands system allows you to expand the power of TitanBot by implementing 
your own features on-the-fly without modifying bot code.

### Moderator
*Force Enabled: True*  
*ID: moderator*  
*Commands: [ "revoke_command_access", "view_revoked_commands", "revoke_module_access", "view_revoked_modules" ]*  
**Description:** The moderator system provides management commands to users with adequate permissions.