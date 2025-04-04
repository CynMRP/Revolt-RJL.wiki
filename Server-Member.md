# Server Member Management

## Key Methods

### Member Information
```java
// Basic member details
String getId()
User getUser()
String getServerId()
Server getServer()
OffsetDateTime getTimeJoined()
String getNickname()
String getEffectiveName()
```

### Role Management
```java
// Get member roles
List<String> getRoleIds()
List<Role> getRoles()

// Modify roles
Member addRoles(List<String> roleIds)
Member removeRoles(List<String> roleIds)
Member modifyRoles(List<String> roleIds)
```

### Server Actions
```java
// Moderation actions
void kick()
void ban(String reason)
Member setTimeout(OffsetDateTime timeout)

// Profile modifications
Member modifyNickname(String nickname)
Member modifyAvatar(String avatarId)
```

## Usage Examples
```java
// Add a role to a member
member.addRoles(Arrays.asList("role_id_1", "role_id_2"));

// Kick a member
member.kick();

// Set a timeout
member.setTimeout(OffsetDateTime.now().plusHours(1));
```

## Special Features
- Server-specific nickname support
- Role management
- Timeout and moderation actions
- Avatar and profile customization