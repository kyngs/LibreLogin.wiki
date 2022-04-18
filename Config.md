**Please note, that the config provided here might not be actual**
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
    register
]
# Should we automatically register all players with a premium nickname?
# !!CRACKED PLAYERS WILL NOT BE ABLE TO REGISTER PREMIUM USERNAMES!!
auto-register=false
database {
    # Database cache time in seconds.
    cache=600
    # The name of the database.
    database=librepremium
    # The host of the database.
    host=localhost
    # The password of the database.
    password=""
    # The port of the database.
    port=3306
    # The user of the database.
    user=root
}
# The default crypto provider. This is used for hashing passwords. Available Providers:
# SHA-256 - Older, not recommended. Kept for compatibility reasons.
# SHA-512 - More safer than SHA-256, but still not recommended. Kept for compatibility reasons.
# BCrypt-2A - Newer, more safe, recommended
default-crypto-provider=BCrypt-2A
# Kick the player, if the password is wrong.
kick-on-wrong-password=false
# The limbo, players should be sent to, when not authenticated. THIS SERVER MUST BE REGISTERED IN THE PROXY CONFIG
limbo=""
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
# This specifies how often players should be notified when not authenticated. Set to negative to disable.
# This includes (but is not limited to):
# - Message in chat
# - Title
milliseconds-to-refresh-notification=10000
# Sets which method should be used for creating fixed UUID when a new player is created.
# See the wiki for further information: https://github.com/kyngs/LibrePremium/wiki/UUID-Creators
# Available Creators:
# RANDOM - Generates a random UUID
# CRACKED - Generates a UUID based on the player's name, the same method as if the server was in offline mode
# MOJANG - If the player exists in the Mojang's database, it will be used. Otherwise, CRACKED will be used.
new-uuid-creator=RANDOM
# The server, player should be sent to, after they're authenticated. THIS SERVER MUST BE REGISTERED IN THE PROXY CONFIG
pass-through=[
    lobby0,
    lobby1
]
# The config revision number. !!DO NOT TOUCH THIS!!
revision=0
# Sets the login/register time limit in seconds. Set to negative to disable.
seconds-to-authorize=-1
# Whether or not to use titles when player is awaiting authentication.
use-titles=true
```