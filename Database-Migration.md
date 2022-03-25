# Migrations implemented
*If your old plugin is not supported (yet), please register as some random user with password "testpassword", and then send me the MySQL DB row of that player to my PMs on Discord.*

- [x] JPremium SHA256
- [ ] JPremium BCrypt 
- [ ] YourOldPlugin Here

# Migration

This is a quick guide to explain how to migrate databases

Locate the following section in config.yml and fill it out:
```yaml
migration:
  on-next-startup: false # Set this to true, remember to set it to false when migration is complete!
  type: "" # Set the migrator, currently, you can only migrate from JPremium(SHA256 only, BCrypt not supported)
  old-database:
    host: "" # Fill the old database host
    port: 3306 # Fill the old database port
    username: "" # Fill the old database username
    password: "" # Fill the old database password
    database: "" # Fill the old database name
    table: "" # Fill the table which contains the data you want to migrate
```

After you do this, restart the proxy, on startup, you should see status messages in the log.

After the migration is complete, shut down the proxy and set on-next-startup to false.

Now all of your data should be migrated, if something goes wrong, open up an issue.
