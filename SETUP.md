# How to setup up the bot for testing

## Step 1: Make bot credentials
1. Go to https://discord.com/developers/applications and create an application
3. In the Bot page, make a note of your Token (or reset token if you can't see it). Also on this page, in the "Priveleged Gateway Intents" section enable all three (presence, server members, message content) and click Save Changes
4. In OAuth2 page, click "bot" in the url generator, then scroll down and click "Administrator". At the bottom there will be a generated url you can paste into a new tab to invite the bot to some server you are admin in (maybe make a new one for testing)

## Step 2: Bot config
1. Make a copy of `_config.js` and call it `config.js`
2. Fill in the `token`
3. For any channels you care about testing, replace the channel id (you can get this by enabling dev mode in discord and then right-click the channel name)
4. I think the bot might crash if you don't replace some of the emoji references, so go ahead and add some custom emoji to your server to use in the config here. You can get the emoji reference thing by typing a backslash before the emoji (eg `\:kabuto:`)

## Step 3: Run the bot
1. `npm ci` if you haven't already
2. `npm start` should get the bot running. If the bot crashes you has errors, you should be able to see them here