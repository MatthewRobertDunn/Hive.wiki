## Example message payload
`{`
   `"sent": "2019-07-03T02:18:28Z"`
   `"seq": 1,`
   `"id": "9903ED01-A73C-4874-8ABF-D2678E3AE23D",`
   `"body": "Hi there, how are you today?"`
`}`

## Sent (sent)
UTC date/time the message was sent in ISO8601 format.

## Sequence (seq)
Always sent as one higher than the last message you've seen. May not be unique globally due to race conditions

## Identifier (id)
Randomly generated GUID, unique per message. 

## Body
Contains the actual message content.
