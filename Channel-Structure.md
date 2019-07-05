## Channel Metadata

The minimum channel metadata is an owner(s), alias, rules, description

```
{
   "channel":{
       "id":  "256 bit guid",
       "alias": "Hive general chat channel!",
       "description": "description",
       "rules": "channel rules",
       "owners": ["publickey1","publickey2" ],
       "admins": ["publickey2","publickey3" ],
   },
   "sig": "signature"
}
```
A single signature by any owner is sufficient to make this document valid. Thus only owners can change this document.
Once created, the hive will store this document unless it hasn't been accessed for more than 12 months.

This document will not be replaced unless a new one has a valid signature by one of the existing owners. 

This document should be published at overlay address id

## Channel Bans
```
{
   "bans":{
       "channelid":  "channelid",
       "users": ["publickey1","publickey2" ],
   },
   "sig": "signature"
}
```
Signature can be any channel owner, or admin.

Users listed in "users" array are banned.

## Channel Invites
```
{
   "invites":{
       "channelid":  "channelid",
       "users": ["publickey1","publickey2" ],
   },
   "sig": "signature"
}
```
Signature can be any channel owner, or admin.

Users listed in "users" array are allowed to join the channel.

## Todo: should there be special block publishers in addition to admins and owners?

