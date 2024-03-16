Discuss Intents

There are 3 Intents currently in discord, Guild Presence, Message content, and Guild Members.

Guild presence provides activity statuses (e.g. what games server members are playing).

Message content and Guild Members are self explanatory.

# `Guild Presence` intent

This intent causes the bot to receive status update events from members (e.g. user xyz is now playing factorio).
In large servers this can cause the bot to seem sluggish as the number of events per second is very high.

## Why should this intent be enabled?

- None really

## Why should be disable this intent?

- Not necessary for the current feature set
- Could be seen as an invasion of privacy by bot users.

## Conclusion

This intent will be disabled.

# `Message content` intent

Message content intent allows access to the message content.

## Why should this intent be enabled?

- Allows for advanced spam/scam detection
- Allows for message based commands (not `/` commands)

## Why should be disable this intent?

- Requires a lot more bandwidth to handle events with message content at high volumes.
- Intent will require verification past 100 servers

## Conclusion

# `Guild Members` intent

`Guild Members` intent should not required, the bot will not scan the member lists of the guilds
the bot is in. 

## Why should this intent be enabled?

- When someone is banned, we could notify other guilds which have that account that they were banned & what for (if they didn't follow the rules in 1 server, what are the chances they'll follow the rules in another?)

## Why should be disable this intent?

## Conclusion