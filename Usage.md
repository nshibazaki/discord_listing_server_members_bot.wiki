# Usage

## Set up Bot User

1. Create Discord Bot User. Bot User Creation can be [Discord Developer Portal](https://discord.com/developers/). You should create Application and create Bot. The Way to create Invite URL is [[Discord Bot Settings]]. Also, you can get API Token here.

2. Invite Bot. Discord Server Administrator can invite. Administrator should access Invite URL, and authorize Bot.



## Set up Bot Application

1. Run `git clone https://github.com/nshibazaki/discord_listing_server_members_bot.git` . 

2. Copy config.json.sample to config.json. And edit token to your API token in config.json.

3. Prepare Node.js and npm execution environment. Discord.js(v12) is require Node.js 12.0.0 or newer.

4. Run `npm install`



## Run Bot Application

1. Run `node listing_server_members.js` on your machine or other.

2. Send message `!member_list` on Discord Server (Any channel is fine as long as the bot can be referenced.).

3. You can get Menber List on your console.