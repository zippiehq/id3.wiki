= Zippie ID3 =

tl;dr: a network for having people generate a deterministic value based on a user-blinded identifier from an authentication provider (assumed to be a oracle); which after de-blinding can be turned into a private key.

The network nodes are always a set of 16 where 10 out of 16 nodes are expected to be honest.

The network nodes DKG together a secret key and they don't collectively have the key, but signatures by key shares beyond threshold of 10 when added up add up to a message signed by the secret key

The network group is decided through a member list & ChainLink VRF beacon is used to pick initial member list at random from stakers

DKG process:
- Each member has already published a secp256k1 public key to chain (or referred to in published IPFS hash)
- Generates verification vectors (public) and secret key contribution (not public) encrypted w/ ECIES against each members (incl. themselves)'s public key and publishes it into IPFS and CID into blockchain
- Each member verifies the contribution share sent to it and stores it
- Each member adds all received secret key contributions to get a single key share for the group
- Anyone can now add together the verification vectors and get the public key of the group
- The whole group now signs the public key of the group and it should be possible to verify those


On-chain (through Cartesi)
==========================

A round-always-increasing drand random beacon is used for randomness

The network nodes are changed 3 at a time per week, removed and picked at random where the new set of nodes will DKG re-share the previous shared private key (requiring at least threshold nodes to agree). These nodes are required to have active ZIPT stake of YY for at least a month.

A group of 16 watchers are selected randomly weekly. They are required to have a ZIPT stake of XX for a year (long term stake) and are incentivised towards reporting truthfully on the performance of the network nodes.

They're obligated to sign a concrete random beacon + vote on node performance on a regular basis.