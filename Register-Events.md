# Registering and Handling Events

## Creating an Event Listener

To handle events, create a class that implements `JDAEvents`:

```java
public class ExampleListener implements JDAEvents {
    @JDAEvent
    public void onMessage(MessageEvent event) {
        User user = event.getAuthor();
        Channel channel = event.getChannel();
        Server server = event.getServer();
        Message message = event.getMessage();
        
        System.out.println("---- Message received ----");
        System.out.println("User: " + user.getEffectiveName());
        System.out.println("Channel: " + channel.getName());
        System.out.println("Server: " + server.getName());
        System.out.println("Message: " + message.getContent());

        if (message.getContent() != null) {
            // Command Handling
            if (message.getContent().equalsIgnoreCase("!ping")) {
                channel.sendMessage("Pong!");
            }
        }
    }
}
```

## Registering the Listener

In your main bot setup, register the event listener:

```java
RJL jda = new RJL("PUT_BOT_TOKEN_HERE");
jda.addEventListener(new ExampleListener());
```

## Key Points
- Use `@JDAEvent` annotation for event methods
- Implement `JDAEvents` interface
- Register listeners with `addEventListener()`