# Role Management

## Core Role Properties
```java
String getId()
String getName()
String getColour()
long getRank()
boolean isHoisted()
```

## Role Manipulation
```java
// Edit role details
CompletableFuture<Role> edit(
    String name, 
    String colour, 
    Boolean hoist, 
    Long rank
)

// Set role permissions
CompletableFuture<Role> setPermissions(long allow, long deny)

// Delete role
CompletableFuture<Void> delete()
```

## Permissions
- Supports granular permission management
- Use `getPermissions()` to retrieve current permissions
- `allow` and `deny` bitfield-based permissions

## Server Context
```java
String getServerId()
Server getServer()
```

## Example Usage
```java
// Edit a role
role.edit("New Role Name", "#FF0000", true, 50L)
    .thenAccept(updatedRole -> {
        // Handle updated role
    });

// Set role permissions
role.setPermissions(
    PermissionFlags.SEND_MESSAGES | PermissionFlags.READ_MESSAGES, 
    0
);
```