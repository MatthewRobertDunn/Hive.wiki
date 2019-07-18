```
{
  alg: "algorithm",
  by: "public-key",
  sig: "signature"
}
```
If 'alg' is not included or not specified, we assume the signature algorithm is the bitcoin 'sign message' algorithm

If 'by' is not included, or not specified,  we already know whose signature this is. Example. Messages are always signed by the sender.

by will typically be the 256 bit ECC key of the signer. 