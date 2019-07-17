# Deprecated, blocks are susceptible to missing message attacks
## Blockchain fork

An attacker joins a channel and tries to inject a completely alternate/parallel blockchain history into other nodes in the channel.

Fix:

Resolve ambiguity by always adopting a block from a trusted node. Trusted nodes are signed into channel metadata by a channel admin.



