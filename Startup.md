# Startup

* [Start Commands](#start-commands)
* [Config File](#config-file)

## Start Commands

In order to start the bot simply execute the following command in the terminal.

```
python3 Main.py
```

This will start running the bot. If this is the first time running the bot a configuration file will be automatically created and loaded up. This is where you need to enter the information discussed below.

## config-file

The config file is automatically created and has fields for:
* GroupMe API Key
* Weather API Key
* Bot Name
* Group Name

Every field except the Weather API Key is required for the bot to run. The GroupMe API Key can be found on the [GroupMe Developer Page](https://dev.groupme.com/) under the "Access Token" tab. The Bot Name is whatever you want the bot to be called and the Group Name is the name of the group you want the bot to join. This cannot be any random group, but instead, one that you are a member of. The Weather API Key is required if you wish to be able to use the weather command when interacting with the bot, but the bot will function perfectly well without it.