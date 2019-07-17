# Deprecated. Blocks will no longer be used due to missing-message attacks 
```
{
   "hash":"sha256 hash of block",
   "sigs":[ {"user":"1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
            "sig":"IGg3yiRoymOEC/rjA9TQK4iak5JskRt29OrLF4bAA9bYQh5fyYoSSDXRIWFfxxun2FnQ8PhfJcuNejY3xSvRd6A="}],
   "block":{
      "prev":"sha256 hash of previous block",
      "messages":[
         {
            "msg":{
               "sent":"2019-07-03T02:18:2Z",
               "from":"1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
               "to":"1AqJt4413W7RkGhiJCZUKojWWm8kM2np1f",
               "id":"ntzWvsYQr0WqscYk5V6u9A==",
               "seq":1,
               "body":"Hi there, how are you today?"
            },
            "sig":"IGg3yiRoymOEC/rjA9TQK4iak5JskRt29OrLF4bAA9bYQh5fyYoSSDXRIWFfxxun2FnQ8PhfJcuNejY3xSvRd6A="
         },
         {
            "msg":{
               "sent":"2019-07-03T02:18:3Z",
               "from":"1HHQ21atacEyV2kTyJdX6teSz4d8KFkNr9",
               "to":"1AqJt4413W7RkGhiJCZUKojWWm8kM2np1f",
               "id":"ntzWvsYQr0WqscYk5V6u9A==",
               "seq":2,
               "body":"I'm great!"
            },
            "sig":"IGg3yiRoymOEC/rjA9TQK4iak5JskRt29OrLF4bAA9bYQh5fyYoSSDXRIWFfxxun2FnQ8PhfJcuNejY3xSvRd6A="
         }
      ]
   }
}
```

# Hash (hash)
Hash of contents of "block:"

# Signatures (sigs)
An an array of public key / signature pairs.  

## User (user)
Public key of a trusted channel member

## Signature (sig)
Bitcoin signature of entire contents of "block:"

# Block (block)
## Hash (hash)
SHA256 hash of previous block

## Messages (messages)
Array of [messages](Message-Structure) in the block

