= Zippie ID3 =

tl;dr: a network for having people generate a deterministic value based on a user-blinded identifier from an authentication provider (assumed to be a oracle); which after de-blinding can be turned into a private key

The network nodes are always a set of 16 where 10 out of 16 nodes are expected to be honest.


The network nodes DKG together a secret key and they don't collectively have the key, but signatures by key shares beyond threshold of 10 when added up add up to a message signed by the secret key

On-chain (through Cartesi)

The network nodes are changed 3 at a time per week at random, based on a drand random beacon and the network re-shares the secret key

The process also elects 16 watchers who are expected to report back network node availability and integrity

The watchers are obligated to submit a recent random beacon signed by a node's key on a regular basis
