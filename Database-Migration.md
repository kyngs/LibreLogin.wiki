# Migrations implemented
*If your old plugin is not supported (yet), please register as some random user with the password "testpassword", and then send me the MySQL DB row of that player to my PMs on Discord.*

- [x] JPremium SHA256
- [x] AuthMe BCrypt
- [x] AuthMe SHA256
- [x] Aegis BCrypt
- [x] DynamicBungeeAuth SHA512
- [x] JPremium BCrypt 
- [ ] YourOldPlugin Here

# Migration

This is a quick guide to explain how to migrate databases

Locate the following section in config.conf and fill it out:
```hocon
migration {
    old-database {
        # The name of the old database.
        database=""
        # The host of the old database.
        host=localhost
        # The password of the old database.
        password=""
        # The port of the old database.
        port=3306
        # The table of the old database.
        table=user-data
        # The user of the old database.
        user=root
    }
    # Migrate the database on the next startup.
    on-next-startup=false
    # The type of the migration. Available Types:
    # JPremium - Can convert from JPremium SHA256
    # AuthMe - Can convert from AuthMe BCrypt and SHA256
    # Aegis - Can convert from Aegis BCrypt
    # DBA-SHA-512 - Can convert from DynamicBungeeAuth, which was configured to use SHA-512
    type=""
}
```
After you do this, restart the proxy, on startup, you should see status messages in the log.

After the migration is complete, shut down the proxy and set on-next-startup to false.

Now all of your data should be migrated, if something goes wrong, open up an issue.
