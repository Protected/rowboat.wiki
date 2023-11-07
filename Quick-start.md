Getting Rowboat up and running is fairly straightforward, but requires a few steps.

First, [[download the files and install dependencies|Initial setup and requirements]].

Running Rowboat once using `node .` should create a default `config.yaml` file in the config folder. You can [[edit this manually or using command line arguments|Config files and parameters]], but the default config file creates a Discord environment called **MyDiscord**. If you want to use Rowboat with Discord, you'll need to fill in the **token** and **server** for this environment in the config file.

## Getting a Discord token

You'll only need to do this once. Head over to the **[Discord Developer portal](https://discord.com/developers/)** and hit **New Application** on the top right corner to create an account for your bot. 

You can set the bot's name and profile picture under `General Information`

Under `Bot`, enable all of the **privileged gateway intents**. Copy your token from this page and paste it in the config file. It will look like this (this is an example value):

`token: ""`

## Getting a Discord Server ID

