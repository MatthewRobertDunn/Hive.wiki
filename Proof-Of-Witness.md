## Introduction
Proof of witness is intended to protect against altering history via pretending a message didn't exist

DHT nodes at the channel's Hive ID keep an official list of all witnessed messages.

When a member of a channel receives a message.

1. Channel member takes the message header and header signature
2. Channel member signs header and signature:
```
{
  "witness":{
    "header": {
      "sent": "2019-07-03T02:18:2Z",
      "from": "1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
      "to": "1AqJt4413W7RkGhiJCZUKojWWm8kM2np1f",
      "id": "ntzWvsYQr0WqscYk5V6u9A==",
     },
   "headerSig": {sig},
   "witnessed": "2019-07-03T02:18:5Z"
  },
  "witnessSig": {sig}
}
```
3. Channel member sends to DHT at channel's Id
4. DHT Nodes perform validation on witness claim
