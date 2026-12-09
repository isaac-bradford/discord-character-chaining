# Discord Character Chaining

A simple Discord bot that only allows "chained messages" in a desired channel.

## Introduction

Have you ever experienced a friend send a symbol or phrase in a Discord channel and then observed another friend send a message with that symbol incremented or duplicated?
Have you then seen yet another person come along and up the previous message of two with three, and beyond?

If you have, then I'm certain that you've witnessed a bad actor come along and ruin the streak by sending a message out of sequence.

If you are such an individual, then you've come to the right place. This Discord bot **will not let you** (or a bad actor) send **any message** besides the next iteration of your symbol or phrase!


# Setup

The setup for this Discord bot will be divided into two steps: [creating the Discord bot](https://github.com/FSV-Venom/discord-character-chaining#creating-the-discord-bot) and [configuring the code](https://github.com/FSV-Venom/discord-character-chaining#configuring-the-code).

## Creating the Discord Bot

If you have not previously been through the process of creating a Discord bot, I would recommend watching a tutorial on [YouTube](https://www.youtube.com/results?search_query=how+to+make+a+discord+bot).
Although, it is not that complicated.

### A quick explanation of the process:

  - Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a new application. Enter a name for your bot, and then click on the "Bot" tab. Click "Add Bot." Keep this tab open for the next steps.

## Configuring the Code

Assuming you've already downloaded the files, (download them now if you haven't!) open the .zip folder, unzip it, and open **config.txt**, you should see four lines.

  - The first line is your chain's number of repititions. Set it accordingly.
If you're starting a new chain, set this number to one. Everytime the correct chain message is sent, the bot will add one repitition to config.txt, so there is no need to change config.txt after it has been set (unless you're creating a new chain). 
  - The second line is the string of characters that you're repeating in your chain. This can be anything from a single character to a poem; it doesn't matter.
  - The third line is the text channel in your Discord server that you want to keep the chain inside.
#### Note: Do not include the '#' at the beginning of your channel's name.
Good Name | Bad Name
-----|-----
chain-spam | #chain-spam
  - The fourth and final line is your Discord bot's token. Find your bot on the [Discord Developer Portal](https://discord.com/developers/applications), and make sure that you're on the "Bot" tab. Directly below the bot's username, you will see the bot's token. Copy the token and paste it onto the fourth line of config.txt

WARNING: DO NOT SHARE YOUR TOKEN WITH ANYONE, AS ANYONE WITH THE BOT'S TOKEN CAN FORCE THE BOT TO EXECUTE THEIR OWN CODE. |
------------------------------------------------------------------------------------------------------------------------- |

If you accidentally leak your bot's token, simply head over to the Discord Developer Portal, and regenerate the bot's token, then repeat the previous step.

# Running the Bot

You're finished creating the bot and configuring the code, now it's time to **ACTIVATE** the bot.

  - Download and install [node.js](https://nodejs.org/en/download/).

  - If you're in an IDE with an intigrated terminal, simply open a new terminal and type: ```node install``` and subsequently ```node character-chain.js```

  - If you're not using an IDE, open the OS's terminal app and type: ```cd path/to/the/bot/```. After you're in the correct directory, type: ```node install``` and subsequently ```node character-chain.js```.

If you did everything correctly, the terminal should output:
```
chainStr = your-string
chainNum = your-number-of-repititions
chainMsg = your-string-repeated-x-times
textChannel = your-text-channel
Success, logged in as: Your-Bot#1234
```

As people continue the chain, the bot will output this same message, but with updated variables, e.g. 'chainNum' would be 6 instead of 5.


# Success!

Congratulations! Your chain is now secure! No longer will trolls mess up your chains inside of Discord!
