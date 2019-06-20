## npm
```Shell
$ npm install twitch-sentry
```

## Or build it yourself:
```Shell
$ git clone https://github.com/spnq/twitch-sentry.git
$ cd twitch-sentry
$ npm install
```

Configure the bot and run 

```Shell
$ npm run build
```


Register your bot as new user at twitch.com, then go to twitchapps.com/tmi, authorize it and save the token.

Go to src/config.ts and change it accordingly:
```javascripts
{
    auth: "",
    botName: "",
    channels: [""],
    defaultChannel: ""
}
```
* auth - Oauth you got from twitchapps.com/tmi.
* botName - Bot's nickname from twitch.com.
* channels - Channels bot connects to.
* defaultChannel - Value with a channel, bot interacts with 

Build the bot with 

```Shell
$ npm run build
```

Then start Sentry with 
```Shell
npm start
```

You should see a message from your bot in the chat.