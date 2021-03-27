= Zippie ID3 =

tl;dr: a network for having people generate a deterministic value based on a user-blinded identifier from an authentication provider (assumed to be a oracle); which after de-blinding can be turned into a private key.

The network nodes are always a set of 16 where 10 out of 16 nodes are expected to be honest.

The network nodes DKG together a secret key and they don't collectively have the key, but signatures by key shares beyond threshold of 10 when added up add up to a message signed by the secret key

The network group is decided through a member list & ChainLink VRF beacon is used to pick initial member list at random from stakers

Process:
- Each candidate has to provide a secp256k1 public key to chain and API endpoint in order to be able to stake and participate as a node
- Before each epoch, each candidate has to provide a stake and this serves to help increase your chances of being picked
- After each new seed, everyone can check the new proposed committee by asking the smart contract
- Generates verification vectors and secret key contribution, encrypted w/ ECIES towards each member's public key and contacts their API endpoint with it; the verification vectors signed by the individual nodes available from any nodes
- The new committee then votes who has passed the criteria of a successful DKG; if there are those that have their deposit slashed and a new random seed is made, based on the previous committee before change. The new committee is then recorded.
- The procedure then repeats after 
 
-- 

DKG process:
- Each member has to provide secp256k1 public key to chain in order to be consider (XXX + stake) and API endpoint
- First 16 members are selected by first random value
- Each member sees the notification of a new random value
- Evaluates if their slot was selected for addition or removal to seed based on random value
- Generates verification vectors (public) and secret key contribution, encrypted w/ ECIES towards each member's public key and contacts their API endpoint with it; accepted by node if indeed it's signed by public key of chosen
- When entire group has published to members their contribution share and stores it and merges it together to get a single key share for group
- When entire group has published, all verification vectors are added up to get the public key of the group
- Each member publishes random value signed with their individual key
- To certify the DKG all combinations of m out of n of signatures should work and previous members can remove themselves
- 7 watchers are elected from set of long-term stakers through VRF who vote on validator performance

On-chain (through Cartesi)
==========================

A round-always-increasing random beacon is used for randomness

The network nodes are changed 3 at a time per week, removed and picked at random where the new set of nodes will DKG re-share the previous shared private key (requiring at least threshold nodes to agree). These nodes are required to have active ZIPT stake of YY for at least a month.

A group of 16 watchers are selected randomly weekly. They are required to have a ZIPT stake of XX for a year (long term stake) and are incentivised towards reporting truthfully on the performance of the network nodes.

They're obligated to sign a concrete random beacon + vote on node performance on a regular basis.