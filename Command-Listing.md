# Main Commands (no parent)
## ping
Returns the current Ping.

Arguments: None.

## uptime
Returns the current uptime

Arguments: None.

## invite
Returns an oauth2 invite to add this bot to your guild

Arguments: None.

## purgeuser (pu)
Purges messages by a specific user.

Arguments: `User`, `Max messages`, `(Optional) Skip amount`

## purgeregexp (purgeregex, pr)
Purges messages that match your provided regex

Arguments: `Regex`, `(Optional) Max Messages`, `(Optional) Skip amount`

## purge (p)
Purges last sent messages

Arguments: `Max Messages`, `(Optional) Skip amount)

## clean (c)
Cleans last messages by this bot and command calls by users

Arguments: None.

## ban (b)
Bans a member from your server.

Arguments: `User`, `(Optional) Reason`

## hackban (hb)
Bans a user from your chat without them being a member

Arguments: `User ID`, `(Optional) Reason`

## kick (k)
Kicks a member from your server

Arguments: `User`, `(Optional) Reason`

## softban (s)
Bans a member and directly unbans them, removing their messages.

Arguments: `User`, `(Optional) Reason`

## mute (m)
Mutes a member

Arguments: `User`, `(Optional) Reason`

## unmute (um)
Unmutes a member

Arguments: `User`, `(Optional) Reason`

## leave
Makes this bot leave your server

Arguments: None.

## tempban
Temporarily bans a member from your server

Arguments: `User`, `Timespan`, `(Optional) Reason`

## tempmute
Temporarily mutes a member.

Arguments: `User`, `Timespan`, `(Optional) Reason`

## schedulepin (sp)
Schedules pinning a message

Arguments: `Message ID`, `Timespan`

## scheduleunpin (sup)
Schedules unpinning a message

Arguments: `Message ID`, `Timespan`

## listbans (lb)
Lists bans

Arguments: None.

## giverole (give, gr)
Grants a member a role that has been configured as a SelfRole.

Arguments: `Role`

## takerole (take, tr)
Revokes a member's role that has been configures as a SelfRole.

Arguments: `Role`

# Reminders (Parent: `reminder`)
## list
Lists your current reminders

Arguments: None.

## set
Sets a new reminder

Arguments: `Timespan`, `Description`

# Informative commands (Parent: `info (i)`)
## user
Gives user info

Arguments: `User`

## guild
Gives guild info

Arguments: None.

## role
Gives role info

Arguments: `Role`

## channel
Gives channel info

Arguments: `Channel`

# Configuration Commands
Guild configuration options can be found at the following page: [Guild Setup](https://github.com/NaamloosDT/ModCore/wiki/Guild-Setup)