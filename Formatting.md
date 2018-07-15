To format a chat channel, an administrator can either use the command `/ch conf format <channelName> <format>` or go to the channel config at `/mstore/massivechannels_channels/channelName`. Once there, when editing the format, it is necessary to keep these in mind:

### Chat Channel Formatting
%playerName% - returns the normal player name

%nickName% - returns a customizable nickname used with **/nick**

%worldName% - returns the name of the world a message was sent in

%message% - returns the message sent

%channelName% - returns the channel name

%local% - returns a localized verb based on the syntax of the message

### Nametag Formatting at /mstore/massivechannels_conf/config.json
%prefix% - returns the prefixes for an assigned player in `config.json`

%suffix% - returns the suffix (like a nickname) for an assigned player

&v - returns the color left off at the end of the prefix