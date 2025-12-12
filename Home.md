## What is ConCoin?
ConCoin is a cryptocurrency with provable randomness. This is achieved through a verifiable delay function and a zero-knowledge proof. These two concepts work together to form a hard to compute random value while still being fast to verify. 
### History of ConCoin
ConCoin was created after a cryptocurrency called VizCoin was exposed. VizCoin was revealed to be neither decentralized nor cryptographically secure.
The authors, C Poof and C Sheev decided to make a decentralized alternative. Sheev proposed the name, and Poof proposed the VDF/ZK hybrid.

## What problem does ConCoin solve?
Commit reveal schemes such as Ethereum's RANDAO provide randomness. However, the last revealer can pre-compute the result and consider whether to bias the result or not. If the outcome is favourable, the attacker would reveal. Otherwise, the attacker can avoid revealing. \
ConCoin solves this issue by making the result difficult to compute, but easy to verify. This is called a Verifiable Delay Function, or VDF.

The [whitepaper about security](https://github.com/user-attachments/files/24119530/Strong.VDF.pdf) is a good start to VDF's and Zero Knowledge Proofs.
Note: We have decided to use Posedion2 hashes instead of SHA-512 for the VDF, as Posedion2 hashes are faster to create proofs with. 
