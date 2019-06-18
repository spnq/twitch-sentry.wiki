#  Add custom commands and responses

Go to custom_messages.json and add you own messages:
```json
{
    "!github":"https://github.com/spnq/twitch-sentry",
    "!email":"spnq@riseup.net"
}
```

#  Add custom periodic messages

Go to periodics.json and add your messages and intervals for them to appear with, for example: 
```json
{
    "messages": [
        {
            "message": "Give a Star @https://github.com/spnq/twitch-sentry",
            "interval": {
                "hours" : 0,
                "minutes": 0,
                "seconds": 10
            }
        }
    ]
}
```
