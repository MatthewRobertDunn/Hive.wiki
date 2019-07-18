```
{
  alg: "algorithm",
  by: "public-key",
  sig: "signature"
}
```
If 'alg' is not specified, we assume the signature algorithm is the bitcoin 'sign message' algorithm

'by' can be unspecified if we already know whose signature this is. Example. Messages are always signed by the sender.