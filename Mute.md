# /mute

## Category
`Moderation`

## Description
The `/mute` command is used to mute a user in a discord server. The duration that a user is muted and other details can be specified by the moderator that runs the command.

## Command usage
`/mute [user] [time]`  
`/mute [user] [time] [reason]`

## Command arguments
`user` The user who you want to mute  
`time` How long you want to mute the user for (add the y, mo, w, d, h, m or s suffix to specify time unit)  
`reason` Why you want to ban the user

## Permissions required
`MANAGE_MESSAGES`

## Result
Mutes the user specified in the `user` argument for a duration specified in the `time` argument.

## Troubleshooting
**ERROR: The `/mute` command doesn't mute the user**<br/>
SOLUTION #1: Make sure that the user you are trying to mute does not have equal or higher permissions than you.<br/> 
SOLUTION #2: Make sure the bot has the required permissions to mute users.<br/> 
SOLUTION #3: Make sure the user the bot is trying to mute does not have higher permissions than the bot<br/> <br/> 

**ERROR: The `/mute` command does not reply/replies with an error code**<br/>
DIRECT OLUTION: Please contact support with the error code (if the bot provides you with one).

*For errors not listed above, please directly contact staff, and if provided applicable, provide the error code in the ticket*
