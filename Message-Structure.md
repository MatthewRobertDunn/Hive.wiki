## Example message payload
```
{
   "msg":
      {
        "sent": "2019-07-03T02:18:2Z",
        "from": "1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
        "to": "1AqJt4413W7RkGhiJCZUKojWWm8kM2np1f",
        "id": "9903ED01-A73C-4874-8ABF-D2678E3AE23D",
        "seq": 1,
        "body": "Hi there, how are you today?"
       },
    "sig": "IGg3yiRoymOEC/rjA9TQK4iak5JskRt29OrLF4bAA9bYQh5fyYoSSDXRIWFfxxun2FnQ8PhfJcuNejY3xSvRd6A="
}
```
## From
Bitcoin exported public key of who the message is from

## To
Bitcoin exported public key of who the message is for

## Sent (sent)
UTC date/time the message was sent in ISO8601 format.

## Sequence (seq)
Always sent as one higher than the last message you've seen. May not be unique globally due to race conditions

## Identifier (id)
Randomly generated GUID, unique per message. 

## Body
Contains the actual message content.

## Signature
Bitcoin message signature of entire contents of msg node. Signed by private key of From