# Bot User Profile

## Core User Information
```java
String getId()
String getUsername()
String getDisplayName()
String getDiscriminator()
```

## Status and Presence
```java
Status getStatus()    // Custom status
boolean isOnline()
boolean isPrivileged()
```

## Avatar and Metadata
```java
Avatar getAvatar()
int getBadges()
int getFlags()
```

## Bot Details
```java
Bot getBot()          // Bot-specific information
String getRelationship()
```

## Status Management
```java
// Status object provides
String getStatusText()
String getPresence()
```

## Bot Owner Information
```java
// Retrieve bot owner ID
String getOwnerId()   // From Bot subclass
```

## Example Usage
```java
// Access bot user details
String botUsername = selfUser.getUsername();
Status currentStatus = selfUser.getStatus();
```