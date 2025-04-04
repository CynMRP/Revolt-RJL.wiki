# User Interactions

## Core User Information
```java
String getId()
String getUsername()
String getEffectiveName()
Avatar getAvatar()
UserStatus getStatus()
```

## Relationship Management
```java
// Friend and Block Operations
void addFriend()
void removeFriend()
void block()
void unblock()

// Mutual Connections
MutualInfo getMutualInfo()
```

## Communication
```java
// Open Direct Message
Channel openPrivateChannel()
```

## User Attributes
- Online status
- Relationship status
- Badges and flags
- Bot information

## Example Usage
```java
// Open DM with a user
Channel dmChannel = user.openPrivateChannel();

// Get mutual friends and servers
MutualInfo mutualInfo = user.getMutualInfo();
```

## Advanced Features
- Avatar and status management
- Relationship tracking
- Bot user detection