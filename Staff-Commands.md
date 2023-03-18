# LibrePremium
`/librelogin <subcommand>` - Needs subcommand - Permission per subcommand

## Reload
`/librelogin reload <subcommand>` - Needs subcommand - Permission per subcommand

### Configuration
`/librelogin reload configuration` - Reloads the configuration - **librepremium.reload.configuration**

### Messsages
`/librelogin reload messages` - Reload the messages - **librepremium.reload.messages**

## User
`/librelogin user <subcommand>` - Needs subcommand - Permission per subcommand

### Info
`/librelogin user info <name>` - Shows information (UUID, Premium UUID, Join Date and Last Seen) about user - **librepremium.user.info**

### Migrate
`/librelogin user migrate <name> <newName>` - Migrates data to a new name, disables autologin if it was enabled. - **librepremium.user.migrate**

### Unregister
`/librelogin user unregister <name>` - Unregisters the user, if someone registers on this name again, they will keep the stuff (inventories, plugin data, etc.) from the old player. - **librepremium.user.unregister**

### Delete
`/librelogin user delete <name>` - Deletes the user. **WARNING: IF YOU DELETE AN USER, THEIR DATA WILL BE LOST FOREVER. CONSIDER USING UNREGISTER INSTEAD** - **librepremium.user.delete**

### Premium
`/librelogin user premium <name>` - Enables autologin for a player - **librepremium.user.premium**

### Cracked
`/librelogin user cracked <name>` - Disables autologin for a player - **librepremium.user.cracked**

### Register
`/librelogin user register <name> <password>` - Registers an user with the specified name and password - **librepremium.user.register**

### Login
`/librelogin user login <name>` - Logs in the supplied user (assuming the user is online and unauthorized) - **librepremium.user.login**

### 2FAOff
`/librelogin user 2faoff <name>` - Disables the user's 2FA - **librepremium.user.2faoff**

### PassChange
`/librelogin user pass-change <name> <password>` - Changes the user's password - **librepremium.user.pass-change**

### Alts
`/librelogin user alts <name>` - Shows other accounts that use the same IP, beware that in some cases even entire villages (consisting of hundreds of people) can have the same IP. - **librelogin.user.alts**