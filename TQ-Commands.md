# TQ Commands

## Slash Commands

### Should we use slash commands?

### Pros:
 - Popup menu in discord that can help you with the commands
 - Easier to implement. 
 - Built in options not available through non slash commands (e.g. age restrictions)
 - Auto Complete

### Cons:
- You are required to use `/` 
- There is a max limit to the number of slash commands that can be registered **See link for limits** [Slash Command Limits](https://discord.com/developers/docs/interactions/application-commands#registering-a-command)
- **See also**: [TQIntents](TQ-Intents#message-content-intent)

## Non Slash Commands

### Should we use non slash commands?

### Pros:
 - Custom prefix
 - No command limits
 - More customizable

### Cons:
 - More code to implement
 - **See also**: [TQIntents](TQ-Intents#message-content-intent)

### Should we do both slash commands AND non-slash commands?

### Pros:
- All of the pros of slash & non-slash commands respectively

### Cons:
- Slash and non-slash commands would still have different feature-sets, and it may be difficult to communicate to a user which supports what.


## Commands

## Server

### Diagnose

#### What does the command do?
- Diagnose a command to find the error

#### Should we have this command?

#### Pros:
 - Helps with figuring out the issue without having to go to the server to look at logs

#### Cons:
 - If we have a diagnose command, then what should failing commands show when not using diagnose? should it do nothing at all? should it be intentionally vague? In the end, it's probably better to just show users the error when they type the command.

### Dashboard

#### What does the command do?
- Sends a message with a link to the dashboard

#### Should we have this command?

#### Pros:
 - Easy way to pull up dashboard

#### Cons:
 - Requires dashboard **See also:** [TQ Dashboard](TQ-Dashboard)

 ### Prefix

#### What does the command do?
- Sets a prefix for commands

#### Should we have this command?

#### Pros:
 - Can choose whatever prefix you would like


#### Cons:
 - Requires us to do non slash 
 commands

## Moderation

### Prefix

#### What does the command do?
- Warns the user that the broke the rules

#### Should we have this command?

#### Pros:
 - Helps with a moderators job with the server
 - Keeps track of warnings
 - Keeps record of reason for warnings


#### Cons:
 - ??

 ### Kick

#### What does the command do?
- 

#### Should we have this command?

#### Pros:
 - Can choose whatever prefix you would like


#### Cons:
 - Requires us to do non slash 
 commands