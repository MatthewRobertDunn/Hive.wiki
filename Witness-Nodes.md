## Introduction
Witness nodes are DHT nodes responsible for keeping a list of message ids, and how many verified witnesses are associated with each message

## API

### POST hive://{channelId}/witness/

Posts a new [Proof Of Witness](Proof-Of-Witness)to this node 

### GET hive://{channelId}/witness/{messageId}

Returns how many valid witnesses there are for this message Id

Response:
```
4
```
### GET hive://{channelId}/witness/

Returns an array of all message Ids, and a count of witnesses

Response:

```
[{id: "messageId1", num: "2"},{id: "messageId2", num: "12"}{id: "messageId3", num: "42"}
```
