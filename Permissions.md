The permission system of Distributor allows you to have a lot of control on what features your players can use and what they are allowed to do in your server.

# Definitions

## Permissible

A permissible is any entity that can be assigned permissions. In our case, its either a player or a group.

## Group

A group allows you to group permissions together. They can be assigned to players or other groups.
For example, you can have an `admin` group that will have moderation permissions.

## Permission

A permission is a string represented of alphanumeric characters separated by dots, such as `distributor.permission`.
They can have 3 different values :
- `true` means the player has the permission and will be allowed the features bound to it.
- `false` means the player does not have the permission and will not be allowed to use the features bound to it.
- `undefined` means the permission is not explicitly set for the player. It is treated as `false`.

Permissions are handled as nodes so a parent permission will propagate its value to its children.
For example if you set `distributor.permission` to `true`, any permission such as `distributor.permission.something` or `distributor.permission.hello.world` will also be `true`, unless you assign an explicit value to these sub-permissions.

# Managing permissions

It's very simple, there are 2 main commands to do this :

- `permission player|group <name> set <permission> true|false`
> This command will set a value for the permission to the given permissible.

- `permission player|group <name> unset <permission>`
> This command will remove the permission from the given permissible.

## Note

- The `name` argument of `permission player <name>` accepts the name of an online player but also the uuid of an offline player.

# Validation

To make sure the permission system is secure, Distributor uses a validation system with cached usids. 
This prevents malicious players from stealing a uuid for getting the permissions bound to it.

By default, Distributor validates players with an unknown uuid. But in some cases, you want to validate uuids with multiple usids, such as players that have a shared uuid across multiple devices.

You can either use the command `identity validate <player>` (requires that the player is online) or use the API :

```java
final MUUID muuid = /* player muuid (uuid + usid) */;
DistributorProvider.get().getPlayerValidator().validate(muuid);
```