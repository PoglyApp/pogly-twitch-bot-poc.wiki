# Intro
First things to note, this bot **does not support sending messages to chat**. If you're looking for that kind of functionality, you'll have to build one yourself and use this repository as an example how to integrate Pogly functionality into it.

As of writing this documentation, Pogly was not designed with bots in mind so some functionality might be a bit scuffed. This will hopefully be made better in the future.

# Setting up the project
To get started, clone the repository on to your computer and install the required NPM packages via ``npm install``.
Once the packages have been installed, open up ``.env`` which is located in the root of the project. There you will find the required configurations for the bot to function.

```
TWITCH_CHANNEL=""
BOT_GUEST_NAME=""

; Pogly cloud: wss://pogly.spacetimedb.com
; You need to use this domain if your module was published by Pogly bot in Pogly Discord
POGLY_DOMAIN=""
POGLY_MODULE=""
POGLY_AUTHENTICATION_KEY=""

COMMAND_PREFI="!"
```

You'll have to fill the required variables with your own information. 

* ``TWITCH_CHANNEL`` is the channel whose chat the bot connects to. As a good rule of thumb, just copy the name from the channel URL.
* ``BOT_GUEST_NAME`` is the name given to the bot when it connects to the Pogly module. While this is not required, you should give the bot a name when running it for the first time as it will most likely be required in a bit.
* ``POGLY_DOMAIN`` is the domain where your Pogly module is hosted in. If you're self-hosting Pogly, **you need to put the same URL here that you use to connect to your module through the website.** If you're using a module hosted by us (Published using the Discord bot), this needs to be ``wss://pogly.spacetimedb.com``.
* ``POGLY_MODULE`` is the name of your Pogly module.
* ``POGLY_AUTHENTICATION_KEY`` is the authentication key for your Pogly module. (Only if required by the module)

Once the ``.env`` is setup, you're ready to run the bot for the first time. You can do so by either running ``npm run start_bot`` or running ``start_bot.bat`` in the project root folder. If everything is setup correctly, you should see: ``Connected to SpacetimeDB! [xxx] @ [xxx]`` in the console.