Rowboat has the following built-in Behavior types. You can have Rowboat load a Behavior by [[declaring it|Config files and parameters]] in `config.yaml`.

You can also [[create your own|Behavior creation]]!

For full details on parameters use the command line argument:

```
node . --behaviorTypes [NAME]
```

## Core Behaviors

### [[Users|Users Behavior]] (and permission providers)

An internal user account system for Rowboat capable of associating each account with a username, Environment-specific identification masks, permissions and metadata. It can be used explicitly or implicitly when cross-platform user account support is required.

### [[Commands|Commands Behavior]]

A system for registering callbacks for text chat-based commands. It has a built-in help system and alias support, and integrates with **Users** for permission-locking commands and providing account information to callbacks.

## Miscellaneous behaviors

### Activity

### Alerts

### BridgeDiscordIRC

### BridgeSimple

### DynamicCommands

### EventLogger

### Memo

### RSS

### SelfService

### Time

## Behaviors that provide simple commands

### DuckDuckGo

### Google

### Random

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