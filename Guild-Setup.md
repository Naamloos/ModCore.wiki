# Guild Setup
ModCore offers lots of customisation options for guilds. Here's a quick runthrough of all options you have.

## ActionLog
ActionLog allows you to log Moderator actions to a webhook URL.
### config actionlog enable/disable
enables / disables ActionLog.
### config actionlog setwebhook `ID` `token`
sets the webhook to log actions to.

## AutoRole
AutoRole allows you to setup a role new members will be granted.
### config autorole enable/disable
enables / disables AutoRole.
### config autorole setrole `role`
sets the role to grant to newly joined members (where `role` is either an ID or a name).

## Error
Error allows you to configure whether command errors should be displayed in chat.
### config error chat `verbosity`
lets you set error logging verbosity. options: `none`, `name`, `namedesc` or `exception`.
### config error chat `verbosity`
lets you set error logging verbosity to action log. options: `none`, `name`, `namedesc` or `exception`.

## InvisiCop
InvisiCop removes messages from users set to invisible, since they break user caches.
### config invisicop enable/disable
enables / disables InvisiCop.

## JoinLog
JoinLog allows you to log members joining/leaving to a channel.
### config joinlog enable/disable
enables / disables JoinLog
### config joinlog setchannel `channel`
sets channel to log new members to. `channel` can either be a name, a mention or an ID.

## LinkFilter
LinkFiler allows you to filter out unsafe links from chat.
### config linkfilter enable/disable
enables/disables linkfilter
### config linkfilter guild exempt/unexempt `invite code`
exempts / unexempts specific guild invites from being sent.
### config linkfilter modules all/booters/invites/iploggers/shocksites/urlshortener default/on/off
sets a specific module to default, on or off.
### config linkfilter role exempt/unexempt `role`
exempts / unexempts specific roles from the link filter.
### config linkfilter user exempt/unexempt `user`
exempts / unexempts specific usersfrom the link filter.

## MuteRole
MuteRole lets you set a role that is granted to muted users
### config muterole `role`
sets the mute role.

## Prefix
Prefix lets you pick this chat's prefix
### config prefix `new prefix`
sets this guild's prefix.

## Reset
Reset lets you reset this guild's configuration
### config reset
resets this guild's config to the initial state.

## RoleState
RoleState will preserve user roles. When a member leaves and rejoins, they will get their old roles back.
### config rolestate enable/disable
enables / disables rolestates.
### config channel ignore/unignore `channel`
(un)ignores a channel from rolestates
### config rolestate role ignore/unignore `role`
(un)ignores a role from rolestates

## SelfRole
SelfRole lets you configure roles users can grant theirselves.
### config selfrole add/remove `role`
adds / removes a role memmbers can (un)grant themselves