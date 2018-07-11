To format a chat channel, an administrator can either use the command `/ch conf format <channelName> <format>` or go to the channel config at `/mstore/massivechannels_channels/channelName`. Once there, when editing the format, it is necessary to keep these in mind:

%playerName% - returns the normal player name
%nickName% - returns a customizable nickname used with **/nick**
%worldName% - returns the name of the world a message was sent in
%message% - returns the message sent
%channelName% - returns the channel name
%local% - returns a localized verb based on the syntax of the message