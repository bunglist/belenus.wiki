# Command Flags

## Flag Tables

### Global Flags

| Long | Short | Description
---|---|---
--help | -h, -? | Returns help for a given command
--set | -s | Sets a switch for a given command
--user | -u | Specifies a user id for a command
@user | | Allows you to tag the user instead of passing the user id
--role | -r | Flag used for a role id or name
--time | -t | Flag used for time
--verbose | -v | Flag returns more data back than normal


### Moderation Flags

| Command | Long | Short | Description 
---|---|---|---
warn | --user | -u | Flag to use a user id
kick | --user | -u | Flag to use a user id
ban | --user | -u | Flag to use a user id 
|| --time | -t | Deletes message for a amount custom time
role | --role | -r | Allows use of role id or name
|| --add | -a | Flag used to add a user to the role
|| --remove | -rm | Flag used to remove a user
|| --user | -u | Flag to use a user id
|| --set | -s | Allows you to set a switch for changing options
|| --name | -n | Flag to change name
mute | --user | -u | Flag to use a user id
|| --time | -t | Flag to give a duration for how long the user gets muted
|| --set | -s | Flag to set how long someone is muted 
note| --user | -u | Flag to use a user id
slow | --set | -s | Sets the default time
|| --time | -t | Flag to use a custom time

### Info

| Command | Long | Short | Description 
---|---|---|---
info | --server | -sr | Returns server stats
|| --bot | -b | Returns bot stats
|| --user | -u | Returns user stats from a user id

### Server
| Command | Long | Short | Description
---|---|---|---
diagnose | --verbose |  -v | Flag will return more information back
prefix | --set | -s | Flag to set prefix
