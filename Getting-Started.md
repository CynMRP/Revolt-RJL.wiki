# Installation Guide

## Creating a Bot on Revolt

### Step 1: Open Bot Settings
1. Open Revolt
2. Click 'Settings' in the bottom left corner
3. Navigate to 'My Bots'

### Step 2: Create a New Bot
1. Click 'Create new bot'
2. Choose a unique username for your bot
3. **Important:** Copy the BOT Token and keep it private

## Setting Up Your Java Project

### Project Setup
1. Create a new Java project
2. Prepare your development environment

### Basic Bot Implementation

```java
public static void main(String[] args) {
    RJL jda = new RJL("PUT_BOT_TOKEN_HERE");
    jda.addEventListener(new ExampleListener());
    
    try {
        // Connect to Revolt
        jda.connect();
        
        // Keep the application running
        System.out.println("Bot is now running.");
    } catch (Exception e) {
        System.err.println("Failed to connect: " + e.getMessage());
        e.printStackTrace();
    }
}
```

## Important Notes
- Keep your bot token confidential
- Maven and Gradle integrations are coming soon
- Ensure you have the latest Java Development Kit installed

## Next Steps
- Create an `ExampleListener` class
- Implement your bot's functionality
- Test your connection