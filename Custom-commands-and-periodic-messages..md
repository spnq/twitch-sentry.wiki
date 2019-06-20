# Add custom commands and responses

Go to src/custom_messages.ts and add you own messages:
```javascript
{
    "!github":"https://github.com/spnq/twitch-sentry",
    "!email":"spnq@riseup.net"
}
```

# Add custom periodic messages

Go to src/periodics.ts and add your messages and intervals for them to appear with in the array, for example: 
```javascript
 [
    {
        message: "Give a Star @https://github.com/spnq/twitch-sentry",
        interval: {
            hours : 0,
            minutes: 0,
            seconds: 10
        }
    }
]
```
