The permission system of Distributor allows you to have a lot of control on what features your players can use and what they are allowed to do in your server.

# Definitions

## Permissible

A permissible is any entity that can be assigned permissions. In our case, its either a player or a group.

## Permission

A permission is a string represented of alphanumeric characters separated by dots, such as `distributor.permission`.
They can have 3 different values :
- `true` means the player has the permission and will be allowed the features bound to it.
- `false` means the player does not have the permission and will not be allowed to use the features bound to it.
- `undefined` means the permission is not explicitly set for the player. It is treated as `false`.

## Group

A group allows you to group permissions together. They can be assigned to players or other groups.
For example, you can have an `admin` group that will have moderation permissions.

# Managing permissions

It's very simple, there are 2 main commands to do this :

- `permission permissible <name> set <permission> true|false`
> This command will set a value for the permission to the given permissible.

- `permission permissible <name> unset <permission>`
> This command will remove the permission from the given permissible.
