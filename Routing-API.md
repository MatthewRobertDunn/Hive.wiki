## Introduction
Hive routing is based on Kademlia and thus has as similar API

## GET http://node/v1/hive/closecontacts?address={address}

Returns a list of contacts closest to the hive address {address} stored in this node's routing table.

## POST http://node/v1/hive/closecontacts

Returns a list of contacts closest to the hive address {address} stored in this node's routing table.
This function differs from the GET version in that it allows you to pass your own node's contact details.

Request:
```
{
  "address": "",
  "requested_by": {
     "address": "",
     "uris": ["http://me:5000"]
  }
}
```
Response:
```
[
  {
     "address": "address1",
     "uris": ["http://node1:5000"]
  },
  {
     "address": "address2",
     "uris": ["http://node2:5000"]
  }
]
```
## GET http://server/v1/address

Returns the target node's hive address as a base64 encoded string

## POST http://node/v1/address

This function differs from the GET version in that it allows you to pass your own node's contact details.

Request:
```
{
   "address": "myaddress",
   "uris": ["http://mynode:5000"]
}
```
Response:
base64 encoded address of node's address.


 


