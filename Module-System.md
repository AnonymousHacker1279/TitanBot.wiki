# Module System
The modular nature of TitanBot allows users to select their own set of features in a server. For example, 
if one wished to disable the entirety of the *Quotes* module, they could modify the module configuration 
to prevent the execution of any commands under that module.

TitanBot currently has six modules. Those are:
- Quotes
- Fun
- Utility
- Genius
- Custom Commands
- Access Control

## Modifying the Module Configuration
Modules can be enabled globally or on a per-server basis. This is done through the management portal, and is
available to users with sufficient clearance. For more fine-grained control, some modules have their own
sections for management on the configuration page.

## Modules
You can find information for each module below.

### Quotes
The quote system allows users to remember the silly stuff they say.

Includes the ability to add/remove/edit, view, search (full text or by author), and list recent quotes.

### Fun 
The Fun system, as the name implies, is a group of mostly useless functions merely for entertainment.

Includes the ability to query InspiroBot for images, get random facts, make the bot speak in channels,
and more.

### Utility
The Utility system provides useful tools and functionalities.

Includes the ability to work with dice/coin flips, get total users in a server, and generate QR
codes with URLs inside. It also contains features to get bot information, such as latency and current
system utilization.

### Genius
The Genius system allows you to interact with the Genius music API.

Includes the ability to search for song lyrics via Genius either by artist/song name, Genius ID,
or Genius URL.

### Custom Commands
The Custom Commands system allows you to expand the power of TitanBot by implementing 
your own features on-the-fly without modifying bot code.

Includes the ability to add/remove, view, and execute custom JS commands. For more information, see
[Custom Commands](https://github.com/AnonymousHacker1279/TitanBot/wiki/Custom-Commands).

### Access Control
The Access Control system allows you to limit feature access for users who misbehave.

Includes the ability to "ban" users from using specific commands or modules.

This is a dated system which may be removed in the future. While it should work in its current
state, it may be superceded by the following [API changes](https://discord.com/developers/docs/change-log#upcoming-application-command-permission-changes).