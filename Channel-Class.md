# Channel Class Reference

## Overview
The `Channel` class represents different types of communication channels in Revolt, including saved messages, direct messages, group chats, and server text/voice channels.

## Channel Types
```java
public enum ChannelType {
    SAVED_MESSAGES,
    DIRECT_MESSAGE,
    GROUP,
    TEXT_CHANNEL,
    VOICE_CHANNEL,
    UNKNOWN
}
```

## Key Methods

### Retrieving Channel Information
- `getId()`: Get unique channel ID
- `getName()`: Get channel name
- `getType()`: Get channel type
- `getDescription()`: Get channel description
- `getServerId()`: Get associated server ID
- `getServer()`: Get Server object

### Messaging Methods
```java
// Send a simple text message
CompletableFuture<Message> sendMessage(String content)

// Send a message with embeds
CompletableFuture<Message> sendMessage(String content, List<MessageEmbed> embeds)

// Fetch channel messages
CompletableFuture<List<Message>> getMessages(int limit)
```

### Channel Management
```java
// Edit channel details
CompletableFuture<Channel> edit(String name, String description, String iconId)

// Delete channel
CompletableFuture<Void> delete()
```

## Special Properties
- Support for different channel types (DM, Group, Server Channels)
- Permission handling
- NSFW flag
- Icon support
- Recipient management

## Example Usage
```java
// Sending a message
channel.sendMessage("Hello, Revolt!")
    .thenAccept(message -> System.out.println("Message sent!"));

// Fetching messages
channel.getMessages(10)
    .thenAccept(messages -> messages.forEach(System.out::println));
```

## Permissions
Supports role-based and default permissions through `PermissionOverrideField`