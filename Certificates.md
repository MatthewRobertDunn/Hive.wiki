Each Hive Peer will be an X509 certificate authority.

This is done to provide Hive with a way of confirming which keypairs beyond to which peer

The certificate heirachy looks like:

* Node CA Certificate
  * Transport Layer Certificate (Used for TLS)
  * Signing Certificate (Used for signing public documents and channel messages)
  * Used for encrypting private messages
  