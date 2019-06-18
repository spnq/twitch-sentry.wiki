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

Register your bot as new user at twitch.com, then go to twitchapps.com/tmi, authorize it and save the token.

Then go to config.json and change it accordingly: 
```json
{
    "auth": "",
    "botName": "",
    "channels": [""],
    "defaultChannel": ""
}
```
Once you done type `npm start at twitch-sentry directory`. After that you should see a message from your bot in the chat.