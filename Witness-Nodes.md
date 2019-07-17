## Introduction
Witness nodes are DHT nodes responsible for keeping a list of message ids, and how many verified witnesses have witnessed each message

## API

### POST hive://{channelId}/witness/

Posts a new [Proof Of Witness](Proof-Of-Witness) to this node 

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
{
   messageIds: ["messageId1","messageId2","messageId3"],
   witnesses: [5,6,10]
}
```
