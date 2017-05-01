# Commands

Commands are divided into 4 categories: *Everyone, Moderators, Streamer, Developer*.

Currently, additions to any of these categories must be made in the `/src/users.js` file.

All commands start with the "!" for consistency with Twitch IRC protocol ....except one very special command ;)

## Everyone

### _Test Command_

Syntax: `!touch`

Returns: "Hey @<username>, that tickles!"

## Moderators

### _Purge_

Syntax: `!snipe <username>`

Returns: "__username__, you've been wounded! Jebaited_emote This is your warning bleedPurple_emote"

### _Timeout_

Syntax: `!snipe <username> [seconds]`

Returns: "__username__, you've been wounded! Jebaited_emote This is your warning bleedPurple_emote [__seconds__ seconds healing time]"

Note: same as **_Purge_** but with a specified time

### _Ban_

Syntax: `!smite <username>`

Returns: "__username__, you are dead! And I'm not sure there's hope of resurrection... GOWSkull_emote"

### _Unban_

Syntax: `!resurrect <username>`

Returns: "HumbleLife_emote __username__, cherish the life of this chat well..."

## Streamer

*still under construction*

## Developer

*still under construction*

# Future Development

(in no particular order)

+ add support for channel specific commands
+ add database for streamer quotes
+ add support for for automated commands (i.e. advertisements for twitter, etc.)
+ add support to call current channel follower count in chat
+ add support to have a new follower alert in chat
+ add support for an "!uptime" command
+ add support for a reason to be given when someone is timed-out
+ add support for chat monitoring and automatic timeout's for blacklisted words
+ add music support
+ add blacklist support for users who abuse certain commands (useful for users who don't request appropriate songs)
+ add support to blacklist urls, songs, etc.