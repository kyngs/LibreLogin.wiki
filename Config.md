```hocon
#  !!THIS FILE IS WRITTEN IN THE HOCON FORMAT!!
#  The hocon format is very similar to JSON, but it has some extra features.
#  You can find more information about the format on the sponge wiki:
#  https://docs.spongepowered.org/stable/en/server/getting-started/configuration/hocon.html
#  ----------------------------------------------------------------------------------------
#  LibrePremium Configuration
#  ----------------------------------------------------------------------------------------
#  This is the configuration file for LibrePremium.
#  You can find more information about LibrePremium on the github page:
#  https://github.com/kyngs/LibrePremium

# Commands that are allowed while the user is not authorized.
allowed-commands-while-unauthorized=[
    login,
    register,
    "2fa",
    "2faconfirm"
]
# Should we automatically register all players with a premium nickname?
# !!CRACKED PLAYERS WILL NOT BE ABLE TO REGISTER PREMIUM USERNAMES!!
auto-register=false
# This section is used for MySQL database configuration.
database {
    # The name of the database.
    database=librepremium
    # The host of the database.
    host=localhost
    # The maximum lifetime of a database connection in milliseconds. Don't touch this if you don't know what you're doing.
    max-life-time=600000
    # The password of the database.
    password=""
    # The port of the database.
    port=3306
    # The user of the database.
    user=root
}
# Should we enable debug mode? This will print out debug messages to the console.
debug=false
# The default crypto provider. This is used for hashing passwords. Available Providers:
# SHA-256 - Older, not recommended. Kept for compatibility reasons.
# SHA-512 - More safer than SHA-256, but still not recommended. Kept for compatibility reasons.
# BCrypt-2A - Newer, more safe, recommended
default-crypto-provider=BCrypt-2A
# Should we fallback players to lobby servers if the server they are on shutdowns? If set to false, they will be kicked.
fallback=true
# Kick the player, if the password is wrong.
kick-on-wrong-password=false
# The limbos, players should be sent to, when not authenticated. THIS SERVER MUST BE REGISTERED IN THE PROXY CONFIG
limbo=[
    limbo0,
    limbo1
]
# This is used for migrating the database from other plugins.
# Please see the wiki for further information: https://github.com/kyngs/LibrePremium/wiki/Database-Migration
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
    # JPremium - Can convert from JPremium SHA256 and BCrypt
    # AuthMe - Can convert from AuthMe BCrypt and SHA256
    # Aegis - Can convert from Aegis BCrypt
    # DBA-SHA-512 - Can convert from DynamicBungeeAuth, which was configured to use SHA-512
    type=""
}
# This specifies how often players should be notified when not authenticated. Set to negative to disable.
# This includes (but is not limited to):
# - Message in chat
# - Title
milliseconds-to-refresh-notification=10000
# The minimum length of a password. Set to negative to disable.
minimum-password-length=-1
# Sets which method should be used for creating fixed UUID when a new player is created.
# See the wiki for further information: https://github.com/kyngs/LibrePremium/wiki/UUID-Creators
# Available Creators:
# RANDOM - Generates a random UUID
# CRACKED - Generates a UUID based on the player's name, the same method as if the server was in offline mode
# MOJANG - If the player exists in the Mojang's database, it will be used. Otherwise, CRACKED will be used.
new-uuid-creator=RANDOM
# The servers player should be sent to when they are authenticated. THE SERVERS MUST BE REGISTERED IN THE PROXY CONFIG.
# The configuration allows configuring forced hosts; the servers in "root" are used when players do not connect from a forced host. Use § instead of dots.
# See: https://github.com/kyngs/LibrePremium/wiki/Configuring-Forced-Hosts
pass-through {
    root=[
        lobby1,
        lobby0
    ]
}
# Should we ping servers to check if they are online, and get their player count? If you disable this, the pinging servers message will still appear in the console, even though the servers will not be pinged.
ping-servers=true
# Should we remember the last server a player was on? This is not recommended for large networks.
remember-last-server=false
# The config revision number. !!DO NOT TOUCH THIS!!
revision=3
# Sets the login/register time limit in seconds. Set to negative to disable.
seconds-to-authorize=-1
# Defines a time in seconds after a player's session expires. Default value is one week (604800 seconds). Set to zero or less to disable sessions.
session-timeout=604800
# This section is used for 2FA configuration.
# !! YOU MUST HAVE PROTOCOLIZE INSTALLED FOR THIS TO WORK !!
# 
# You can find more information on the wiki: https://github.com/kyngs/LibrePremium/wiki/2FA
totp {
    # Should we enable TOTP-Based Two-Factor Authentication? If you don't know what this is, this is the 2FA used in applications like Google Authenticator etc.
    # I heavily suggest you to read this wiki page: https://github.com/kyngs/LibrePremium/wiki/2FA
    enabled=true
    # The label to be displayed in the 2FA app. Change this to your network name.
    label="LibrePremium Network"
}
# Whether or not to use titles when player is awaiting authentication.
use-titles=true
```
