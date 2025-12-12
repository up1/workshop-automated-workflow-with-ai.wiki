## Get data from webhook
```
{{ $json.body.events[0].message.text }}
```

## Reply
* POST https://api.line.me/v2/bot/message/reply
* Credential Type = Bearer Auth
* Send body
  * Using JSON
```
{{ { "replyToken": $('Called Webhook from LINE').item.json.body.events[0].replyToken, "messages": [ { "type": "text", "text": $json.output } ] } }}
```