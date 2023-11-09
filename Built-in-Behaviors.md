Rowboat has the following built-in Behavior types. You can have Rowboat load a Behavior by [[declaring it|Config files and parameters]] in `config.yaml`.

You can also [[create your own|Behavior creation]]!

For full details on parameters use the command line argument:

```
node . --behaviorTypes [NAME]
```

## Core Behaviors

### [[Users 📄|Users Behavior]] (and permission providers)

An internal user account system for Rowboat capable of associating each account with a username, Environment-specific identification masks, permissions and metadata. It can be used explicitly or implicitly when cross-platform user account support is required.

### [[Commands 📄|Commands Behavior]]

A system for registering callbacks for text chat-based commands. It has a built-in help system and alias support, and integrates with **Users** for permission-locking commands and providing account information to callbacks.

## Miscellaneous behaviors

### Activity

Cross-environment Behavior that registers users' latest activity and provides `!seen` and `!last` commands.

### Alerts

Allows users to create rules for receiving alerts via private message when Rowboat sends messages matching custom regular expression filters.

### BridgeDiscordIRC

Bridges a multi-channel Discord server with a single IRC channel. This is a smart bridge that translates style codes, mentions, etc.

### BridgeSimple

A straightforward bridge that can be used to connect any two Environments.

### DictionaryGame

Implements a game that allows users to input dictionary entries and then randomly queries users on those entires against a timer. For assistance with language learning.

### DynamicCommands

A `Commands` extension that lets users dynamically create custom chat commands for other others. Custom commands support randomized custom replies, argument substitution and statistics tracking (useful for polling).

### EventLogger

Behavior for logging events that functions separately from the internal Logger. By default provides logging for Joins, Parts and Messages, but other Behaviors can use it for logging additional event types. [[Commands|Commands Behavior]] can use it for logging command usage as well.

### Memo

Cross-environment system for storing messages that will be delivered to another user on activity, using the `!memo` command. Supports [[Users|Users Behavior]] accounts.

### RSS

Tracks RSS or Atom feeds and sends new entries as messages to an Environment. Supports Embeds when used with Discord Environments.

**Warning**: This Behavior can be resource intensive and slow down the node process.

### SelfService

A [[Users|Users Behavior]] add-on that lets users manually register their own accounts or link identities across multiple Environments. Adds the commands `!register`, `!link` and `!whoami`.

### Time

Lets users register a political timezone for themselves (from the [tz database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)), see other users' local time and compare their time offsets.

## Behaviors that provide simple commands

### DuckDuckGo

Perform a DuckDuckGo search using the `!duck` command. Supports image and video searches and several filter options.

### Google

Perform a Google search using the `!google` command. Requires a valid Google API key. Supports passthrough of some API parameters.

### Random

Generate random numbers, roll dice and shuffle lists using `!random`, `!roll`, `!shuffle` and `!pick`.

### Whois

## Discord-specific Behaviors

### DiscordChannelDownload

### DiscordPing

### DiscordPresenceTracker

### DiscordReactionChannels

### DiscordReactionCounter

### DiscordReactionRoles

### DiscordTempVoice

### DiscordTimeRoles

### DiscordVoiceText

### Grabber and SongRanking

### Radio

## VRChat API integrations

### VRChat

### VRChatGroups

### VRChatFavorites

### VRChatPhotos

## Retired Behaviors

The following Behaviors used to exist in previous versions of Rowboat, but are currently retired or pending reimplementation:

- **Alpha**: Wolfram Alpha integration.
- **AOW**: PBEM Age of Wonders alerts provider.
- **DiscordChannels**: Dynamic channel system for older versions of Discord.