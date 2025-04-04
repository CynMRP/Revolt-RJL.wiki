# Embed Message Builder

## Creating Embeds

### Basic Embed
```java
EmbedBuilder embed = new EmbedBuilder()
    .setTitle("My Embed")
    .setDescription("This is an example embed")
    .setColor("#16c3c9");

// Send the embed
channel.sendMessageEmbeds(Arrays.asList(embed.build()));
```

## Available Methods
- `setTitle(String title)`: Set embed title
- `setTitle(String title, String url)`: Set title with clickable URL
- `setDescription(String description)`: Add description text
- `setUrl(String url)`: Set embed URL
- `setColor(String color)`: Set embed color (hex or CSS color)
- `setIconUrl(String iconUrl)`: Set icon image
- `setMedia(String mediaId)`: Add media attachment

## Advanced Usage
```java
EmbedBuilder embed = new EmbedBuilder()
    .setTitle("Server Information", "https://example.com")
    .setDescription("Details about our awesome server")
    .setColor("#3498db")
    .setIconUrl("attachment_id_here");
```

## Modifying Existing Embeds
```java
// Create a copy of an existing embed to modify
EmbedBuilder modifiedEmbed = EmbedBuilder.fromEmbed(existingEmbed)
    .setDescription("Updated description");
```

## Best Practices
- Use hex colors for consistency
- Keep titles and descriptions concise
- Utilize URL and media features for rich embeds