The config can be found in /mstore/massivechannels_conf/conf.json

Below are the default values:
```json
{
  "defaultChannel": "General", # sets the first, default channel name
  "banTermsInChat": false, # enables the chat filter connected to 'bannedTerms' below
  "nickEnabled": false, # enable the nickname command (experimental)
  "bannedTerms": [ # banned chat terms
    "frick",
    "uruguay"
  ],
  "permissionsPrefix": { # nametag prefixes and their affiliated nodes
    "massivechannels.tag.admin": "&e+"
  }
}
```