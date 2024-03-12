Discuss Intents

There are 3 Intents currently in discord, Guild Presence, Message content, and Guild Members.

Guild presence provides activity statuses (e.g. what games server members are playing).

Message content and Guild Members are self explanatory.

`Guild Presence` intent is not required for the current feature set of this bot,
the bot will not look at the activities of server members.

`Message content` intent is required, the bot must be able to access the contents of messages
to determine if they violate scam/spam rules.

`Guild Members` intent is not required, the bot will not scan the member lists of the guilds
the bot is in. 