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

Then go to config.js and change it accordingly: 
```javascript
exports.auth = ''; //Oauth you got from twitchapps.com/tmi
exports.botName = ''; //Bot's nickname from twitch.com
exports.channels = ['']; //Channels bot able to connect
exports.testChannel = ''; //Value with a channel, using for testing purposes 
```
Once you done type `npm start at twitch-sentry directory`. After that you should see a message from your bot in the chat.
