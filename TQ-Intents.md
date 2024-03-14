Discuss Intents

There are 3 Intents currently in discord, Guild Presence, Message content, and Guild Members.

Guild presence provides activity statuses (e.g. what games server members are playing).

Message content and Guild Members are self explanatory.

# `Guild Presence` intent

`Guild Presence` intent is should not required for the current feature set of this bot,
the bot will not look at the activities of server members.

## Why should this intent be enabled?

## Why should be disable this intent?

## Conclusion

# `Message content` intent

Message content intent allows access to the message content.

`Message content` intent may be required, the bot must be able to access the contents of messages
to determine if they violate scam/spam rules.

## Why should this intent be enabled?

- Allows for advanced spam/scam detection
- Allows for message based commands (not `/` commands)

## Why should be disable this intent?

- Requires a lot more bandwidth to handle events with message content at high volumes.

## Conclusion

# `Guild Members` intent

`Guild Members` intent should not required, the bot will not scan the member lists of the guilds
the bot is in. 

## Why should this intent be enabled?

## Why should be disable this intent?

## Conclusion