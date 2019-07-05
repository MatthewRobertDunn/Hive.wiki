## Channel Metadata

The minimum channel metadata is an owner(s), alias, rules, description

```
{
   "channel":{
       "alias": "Hive general chat channel!",
       "description": "description",
       "rules": "channel rules",
       "owner": ["publickey1","publickey2" ]
   },
   "signed": "signature"
}
```
A single signature by any owner is sufficient to make this document valid. Thus only owners can change this document.
Once created, the hive will store this document unless it hasn't been accessed for more than 12 months.

This document will not be replaced unless a new one has a valid signature by one of the existing owners. 

This document should be published at overlay address sha256(alias)
