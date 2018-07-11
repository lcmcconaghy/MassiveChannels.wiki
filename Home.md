# MassiveChannels Documentation
This page is the hub page for information related to MassiveChannels

### Commands

**/ch:** Main command

**/ch create <channelName> [channelColour]:** Creates a new chat channel, can be assigned a colour [optional]

**/ch desc <channelName> <description>:** Sets a channel description visible in the 'information' and 'list' commands

**/ch focus <channelName>:** Assigns a player to actively chat in a specific channel

**/ch info <channelName>:** Displays relevant channel information

**/ch join <channelName>:** View the messages of a channel

**/ch leave <channelName>:** Stop seeing the messages of a channel

**/ch list:** List all channels

**/ch rename <channelName>:** Rename a channel

**/ch remove <channelName>:** Delete a channel


**/ch shortcut add <channelName> <shortcut>:** Set a quick switch shortcut [(more on shortcuts)](https://github.com/lcmcconaghy/MassiveChannels/wiki/Shortcuts)

**/ch shortcut remove <channelName> <shortcut>:** Remove a quick switch shortcut [(more on shortcuts)](https://github.com/lcmcconaghy/MassiveChannels/wiki/Shortcuts)


**/ch configure colour <channelName> <colour>:** Change channel's assigned colour

**/ch configure distance <channelName> <innerRadius> <outerRadius>:** Change radii of a channel

**/ch configure obf <channelName> <obfuscationStatus>** [(more on obfuscation)](https://github.com/lcmcconaghy/MassiveChannels/wiki/Obfuscation)

**/ch configure perm <channelName> <permissionTitle>** [(more on permissions)](https://github.com/lcmcconaghy/MassiveChannels/wiki/Permissions)


**/mute <playerName> [minutes]:** Mute player, with time in minutes [optional, default 5]

**/unmute <playerName>:** Unmute a muted player

### Permissions
```yml
permissions:
  massivechannels.default:
    children:
      massivechannels.default.join: true #allows usage of /ch join
      massivechannels.default.leave: true #allows usage of /ch leave
      massivechannels.default.focus: true #allows usage of /ch focus
      massivechannels.default.info: true #allows usage of /ch info
      massivechannels.default.list: true #allows usage of /ch list
  massivechannels.configure:
    children:
      massivechannels.configure.distance: true  #allows usage of /ch configure distance
      massivechannels.configure.permission: true  #allows usage of /ch configure perm
      massivechannels.configure.tag: true  #tbd
      massivechannels.configure.shortcut.add: true #allows usage of /ch shortcut add
      massivechannels.configure.shortcut.remove: true  #allows usage of /ch shortcut remove
      massivechannels.configure.colour: true  #allows usage of /ch configure colour
      massivechannels.configure.desc: true  #allows usage of /ch configure desc
      massivechannels.configure.obfuscate: true #allows usage of /ch configure obf
  massivechannels.nick:
    children:
      massivechannels.nick.see: true #allows usage of /nick see
      massivechannels.nick.change: tru  #allows usage of /nick change
      massivechannels.nick.set: true #allows usage of /nick set
  massivechannels.*:
    children:
      massivechannels.default: true
      massivechannels.configure: true
      massivechannels.nick: true
      massivechannels.channel.create: true #allows usage of /ch create
      massivechannels.channel.remove: true #allows usage of /ch remove
      massivechannels.admin.mute: true #allows usage of /mute
      massivechannels.admin.unmute: true #allows usage of /unmute
      massivechannels.chat.*: true #allow untempered access to chat in all channels
      massivechannels.view.*: true #allow untempered viewership to all channels
```