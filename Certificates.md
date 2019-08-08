Each Hive Peer will be its own X509 certificate authority.

This is done to provide Hive with a way of confirming which keypairs beyond to which peer

The certificate hierarchy looks like:

* Node Root CA Certificate
  * Transport Layer Certificate (Used for TLS)
  * Signing Certificate (Used for signing public documents and channel messages)
  * Used for encrypting private messages
  
Each node will register onto the network by using its root certificate