# Obtaining
You can obtain the plugin from the following sources:
  - [Github Releases](https://github.com/kyngs/LibrePremium/releases)
  - [SpigotMC page](https://www.spigotmc.org/resources/librepremium-bungee-velocity.101040/)

# Installation

Turn off the proxy. 

Download the jar file and place it in your plugins folder.

Start the proxy.

A message like this will print to the console:
```
[16:39:51 INFO] [librepremium]: Loading configuration...
[16:39:51 WARN] [librepremium]: !! A new configuration was generated, please fill it out, if in doubt, see the wiki !!
```

Configure the config.conf file generated in the plugin's folder.
The configuration includes comments, to help you configure the plugin.

# Limbo
You need to choose and secure your Limbo. Most people use standard Minecraft servers as a limbo, this is insecure, overkill and can't hold many players.
I personally recommend [NanoLimbo](https://www.spigotmc.org/resources/nanolimbo-1-8-1-18.86198/) as a Limbo server, it is lightweight, configurable, and can hold hundreds if not thousands of players.

**Currently NanoLimbo does not work with 1.18.2 (ViaVersion will not help), you can fix this by setting the spawn on Y 400 or higher.**

# Migration
**This is an important step so that your players do not lose their data.**

## Migrating from an Offline Mode server that didn't have any authorization plugin
When configuring LibrePremium locate the `new-uuid-creator` option in the config and set it to CRACKED

This should make sure that your players do not lose their stuff.
```hocon
new-uuid-creator=CRACKED
```
## Migrating from an Online Mode server
When configuring LibrePremium locate the `new-uuid-creator` option in config and set it to MOJANG

This should make sure that your online mode players do not lose their stuff.
```hocon
new-uuid-creator=MOJANG
```
## Migrating from authorization plugin
Please refer to [[Database Migration]]

# What comes next?
Now you should be ready to go, thanks for choosing LibrePremium as your authorization plugin.
I recommend you to read other articles on the wiki, so you can explore all of LibrePremium's possibilities.
