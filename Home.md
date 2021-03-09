= Zippie ID3 =

tl;dr: a network for having people generate a deterministic value based on a user-blinded identifier from an authentication provider (assumed to be a oracle); which after de-blinding can be turned into a private key.

The network nodes are always a set of 16 where 10 out of 16 nodes are expected to be honest.

The network nodes DKG together a secret key and they don't collectively have the key, but signatures by key shares beyond threshold of 10 when added up add up to a message signed by the secret key

On-chain (through Cartesi)
==========================

A round-always-increasing drand random beacon is used for randomness

The network nodes are changed 3 at a time per week, removed and picked at random where the new set of nodes will DKG re-share the previous shared private key (requiring at least threshold nodes to agree). These nodes are required to have active ZIPT stake of YY for at least a month.

A group of 16 watchers are selected randomly weekly. They are required to have a ZIPT stake of XX for a year (long term stake) and are incentivised towards reporting truthfully on the performance of the network nodes.

They're obligated to sign a concrete random beacon + vote on node performance on a regular basis.