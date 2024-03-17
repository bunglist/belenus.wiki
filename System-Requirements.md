# System Requirements
[NASA Guide: How to Write a Good Requirement](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)

**Work in progress...**

_Please add thoughts or notes to be integrated into this doc in italics_

## Hosting
1. System shall be hosted on low cost (cloud) virtual machine(s)
1. Deployment shall require no specialist skills
1. Deployment process shall be fully documented with step-by-step instructions
1. Database shall be able to run either on the same node or a separate one

### Scalability
* _Intents?_ **discuss** [TQ Intents](TQ-Intents)
* _Sharding?_ **discuss** [TQ Sharding](TQ-Sharding)

### Modularity

## Operation
### Commands
* _Specify command structure_ **discuss** [TQ Commands](TQ-Commands)
* _Use slash commands?_ **discuss** [TQ Commands](TQ-Commands)
* _Web dashboard?_ **discuss** [TQ Dashboard](TQ-Dashboard)
* Errors parsing commands must be communicated to the user clearly
  * E.G. `^ban --time two weeks @abc` => `two` could not be parsed into a time.

### User Roles
1. Permissions shall be controlled by assignment of roles to users
1. Default role structure shall be provided for moderator and admin roles
1. Users with the appropriate role shall be able to create new roles
1. Users with the appropriate role shall be able to edit existing roles
1. Users with the appropriate role shall be able to delete existing roles
1. Users with the appropriate role shall be able to add users to existing roles
1. Users with the appropriate role shall be able to remove users from existing roles
1. Users with the appropriate role shall be able to configure the capabilities of a role
1. Elective roles shall be assignable by a user to themselves by clicking on an emote reaction (configurable by admin)
1. Elective roles shall be assignable by a user to themselves during Discord's server "onboarding" process (configurable by admin)
1. Staff roles shall have an enforced hierarchy (configurable by admin)
1. Staff role capabilities shall only be usable on roles lower in the hierarchy
1. User role configuration and operation shall be fully documented with step-by-step instructions

### Basic Admin Features
1. Staff users with the appropriate role shall be able to Kick users and optionally purge X days of previous messages
1. Staff users with the appropriate role shall be able to Ban users and optionally purge X days of previous messages
1. Staff users with the appropriate role shall be able to Purge X days of a user's previous messages
1. Staff users with the appropriate role shall be able to add informative pre-configured responses to short codes (such as FAQ or Rule responses)
1. Basic admin feature configuration and use shall be fully documented with step-by-step instructions

_what about adding a ban reason? If that comes under "basic admin feature configuration", then it probably needs to be more specific_

### Basic User Features
1. Users shall be able to trigger informative messages pre-configured by staff, for example: responding to frequently asked questions

### Advanced Features

#### Spam control
1. Spam detection rules shall be able to detect repeated posts and trigger an admin-configurable reaction
1. Spam detection shall be able to detect posts matching a regular expression from a predefined list and trigger an admin-configurable reaction

#### Raid Management
1. Lockdown mode shall be provided to the admin to prevent all non-admins from talking in all channels
1. Panic mode shall be provided to the admin to prevent all new joins from talking in channels

#### Backup and restore
1. Staff users with the appropriate role shall be able to request a backup of the server's state
1. Staff users with the appropriate role shall be able to restore a server's permmissions and channels state from a backup.

## Maintenance
1. System maintenance shall be automated where possible
1. System maintenance shall not require specialist skills
1. Maintenance processes shall be fully documented with step-by-step instructions
### Backup and Restore
1. System configuration shall be backed up at regular intervals (configurable by admin)
1. System configuration shall be able to be restored from backup by an admin
1. The backup process shall be fully documented with step-by-step instructions
1. The restore process shall be fully documented with step-by-step instructions