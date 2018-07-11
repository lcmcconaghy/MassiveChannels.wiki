By default, no channel will require a special permission to view or send messages. However, if an admin feels it necessary to create a private channel that only certain players may view or chat in, this is where the '/ch perm' command will become necessary. The syntax is as follows:

`/ch configure perm <channelName> <perm>`

So, for example, if an admin were to type: `/ch configure perm Team team`, then the permission node necessary to view messages in `Team` would be `massivechannels.view.team`, and the permission to send messages would be `massivechannels.chat.team`.

If an admin would like to create an announcement channel, in which only admins could send messages but all players would see the messages, then they would only give all players the `massivechannels.view.team` permission node. This would give them viewership, but refuse them chatting privileges.