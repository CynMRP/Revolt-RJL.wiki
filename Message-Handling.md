# Message Handling

## Core Message Operations
```java
// Message retrieval
String getId()
User getAuthor()
String getContent()
Channel getChannel()

// Advanced features
List<MessageEmbed> getEmbeds()
List<User.Avatar> getAttachments()
List<String> getMentions()
```

## Message Interactions
```java
// Edit message
CompletableFuture<Message> edit(String content)
CompletableFuture<Message> edit(String content, List<MessageEmbed> embeds)

// Message management
CompletableFuture<Void> delete()
CompletableFuture<Void> pin()
CompletableFuture<Void> unpin()

// Reactions
CompletableFuture<Void> addReaction(String emojiId)
CompletableFuture<Void> removeReaction(String emojiId)
CompletableFuture<Void> clearReactions()
```

## Message Builder
```java
// Create complex messages
Message.Builder messageBuilder = new Message.Builder()
    .setContent("Hello!")
    .addEmbed(embedObject)
    .addAttachment("attachment_id")
    .addReply("message_id", true);
```

## Advanced Features
- Mentions tracking
- Embed support
- Attachment handling
- Reaction management
- Masquerade support

## Example Usage
```java
// Send a reply
message.reply("Thanks!", true)
    .thenAccept(replyMessage -> {
        // Handle sent reply
    });
```