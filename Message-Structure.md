## Example message payload
```
{
  msg:{
    "header": {
      "sent": "2019-07-03T02:18:2Z",
      "from": "1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
      "to": "1AqJt4413W7RkGhiJCZUKojWWm8kM2np1f",
      "id": "ntzWvsYQr0WqscYk5V6u9A==",
     },
   "headerSig": {sig},
     "body": {
       "reply": "messageId",
       "txt": "Hi there, how are you today?"
     },
  },
 "msgSig": {sig}
}
```
## From
Bitcoin exported public key of who the message is from. If the from field is missing, we assume the message is from the public key used to sign the header

## To
Bitcoin exported public key of who the message is for

## Sent (sent)
UTC date/time the message was sent in ISO8601 format.

## Identifier (id)
Randomly generated GUID, unique per message. 

## Reply (reply)
Optional, this message is a reply to message indicated

##  Text (txt)
Actual content of message.

## Signature
Bitcoin message signature of entire contents of indicated node. Signed by private key of From