# Discuss Commands
**We can edit this as needed made an actual TQ Commands**  
The listed commands will be used via the slash commands built into discord (optionally you can set a prefix and use them as non slash commands) 
- See Also: [Command Flags](Command-Flags)

## Server

### diagnose

- Command will run a command and if there is an error with the command it will return the error.
- Argument Options
  1. diagnose _commandName_

### dashboard

- Command will send a dm to the user with a link to the dashboard (user needs permissions to use dashboard)
- Argument Options
  1. dashboard

- See Also: [TQ Dashboard](TQ-Dashboard)

### prefix

- Command will set a prefix to use slash commands with a different prefix
- Argument Options
  1. prefix _newPrefix_

## Moderation

### warn

- Command will give the user a warning (optional send user a direct message with warning information)
- Argument Options
  1. warn _userId_ _reason_

### kick

- Command will kick the user
- Argument Options
  1. kick _userId_ _reason_

### ban

- Command will ban the user
- ban _userId_ &d3 _reason_
  - &d3 will purge 3 days of messages
  - &w2 will purge 2 weeks of messages
  - &a will purge all messages

### role

- Command will do an action with a role based on arguments given (e.g. give user a role, change role color, return information about a role)
- Argument Options
  1. add _roleId_ _userId_
  2. remove _roleId_ _userId_
  3. change _roleId_ _color_ (bot will respond with embed showing examples of colors with color selection to react with)
  4. change _roleId_ _name_ _newName_
  5. info _roleId_ (bot will respond with an embed showing information about the role matching the id provided)

### mute

- Command will mute a user (Optional argument for muting for a length of time)
- Argument Options
  1. mute _userId_ _reason_ _duration_

### clean

- Command will clean bot messages from the channel the command was used in
- Argument Options
  1. clean

- Are you sure this is necessary? I imagine the bot would have to iterate through every message ever sent in the channel to find it's messages, which would be a huge stress on bandwidth. 

### note

- Command will send the user a dm with information on next steps (e.g. add note, view notes, remove note)
- Command will only work for users with moderation permissions or higher
- Argument Options
  1. note

### slow [minimum time per message, default: 3 seconds]

- Command will put the channel it was used in slowmode
- Argument Options
  1. slow

## Stats

### stats

- Command will send a message in the channel the command was sent in with information about a user
- Argument Options
  1. stats

### server

- Command will send a message in the channel the command was sent in with information about the server
- Argument Options
  1. server

### bot

- Command will send a message in the channel the command was sent in with information about the bot
- Argument Options
  1. bot
 
## help command

- Command can be run with a `-h`, `-?` or `--help` flag to any given command
- Command can be run with `[prefix] man [opt. sect. number] command`
- Command will send an embed with pagination in the channel with help topics.
- Argument Options
  1. help
- Similar to Linux manpages.
- Sections list:
  1. contain help with commands
  2. reserved for module level help (version 2)
  3. bot features help

## Custom Commands

### custom

- Command will create a custom command (will also be available in the web dashboard [if applicable])
- Argument Options
  1. custom enable _commandName_
  2. custom disable _commandName_
