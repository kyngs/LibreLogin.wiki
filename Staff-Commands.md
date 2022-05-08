# LibrePremium
`/librepremium <subcommand>` - Needs subcommand - Permission per subcommand

## Reload
`/librepremium reload <subcommand>` - Needs subcommand - Permission per subcommand

### Configuration
`/librepremium reload configuration` - Reloads the configuration - **librepremium.reload.configuration**

### Messsages
`/librepremium reload messages` - Reload the messages - **librepremium.reload.messages**

## User
`/librepremium user <subcommand>` - Needs subcommand - Permission per subcommand

### Info
`/librepremium user info <name>` - Shows information (UUID, Premium UUID, Join Date and Last Seen) about user - **librepremium.user.info**

### Migrate
`/librepremium user migrate <name> <newName>` - Migrates data to a new name, disables autologin if it was enabled. - **librepremium.user.migrate**

### Unregister
`/librepremium user unregister <name>` - Unregisters the user, if someone registers on this name again, they will keep the stuff (inventories, plugin data, etc.) from the old player. - **librepremium.user.unregister**

### Delete
`/librepremium user delete <name>` - Deletes the user. **WARNING: IF YOU DELETE AN USER, THEIR DATA WILL BE LOST FOREVER. CONSIDER USING UNREGISTER INSTEAD** - **librepremium.user.delete**

### Premium
`/librepremium user premium <name>` - Enables autologin for a player - **librepremium.user.premium**

### Cracked
`/librepremium user cracked <name>` - Disables autologin for a player - **librepremium.user.cracked**

### Register
`/librepremium user register <name> <password>` - Registers an user with the specified name and password - **librepremium.user.register**

### Login
`/librepremium user login <name>` - Logs in the supplied user (assuming the user is online and unauthorized) - **librepremium.user.login**

### 2FAOff
`/librepremium user 2faoff <name>` - Disables the user's 2FA - **librepremium.user.2faoff**