# /ban

## Category
`Moderation`

## Description
The `/ban` command is for banning users/bots from a discord server.

## Command usage
`/ban [user]`   
`/ban [user] [reason]`

## Command arguments
`user` The target user you want to ban  
`reason` The reason you want to ban the user **<-- OPTIONAL ARGUMENT**

## Permissions required
`BAN_USERS`

## Result
Bans the user specified in the `user` argument.

## Troubleshooting
**ERROR: "I cannot ban that user" (or related message)**   
SOLUTION: The user has a role higher than you in the role hierarchy, and thus cannot be banned by you

**ERROR: "Unable to get that user's information" (or related message)**  
SOLUTION: The user may not exist in the server, perhaps he was already banned in the meantime

*For errors not listed above, please directly contact staff, and if provided applicable, provide the error code in the ticket*