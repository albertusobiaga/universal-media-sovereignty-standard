# Second-Hand Digital Market

One of the most requested features in digital ownership is the ability to resell or trade digital assets, much like physical discs or cartridges. By utilizing a decentralized sovereign license, a true second-hand digital market becomes viable.

## Distributed Data Contract Royalties
In the physical world, when a user sells a used game to a retail store or another player, the original publisher receives nothing from that secondary sale.

With Sovereign Licenses, the Distributed Data Contract enforces a **programmable royalty fee** (e.g., 5-10%) on all secondary transfers, executing the revenue split algorithmically at the protocol level. 
* **Publisher Incentive:** This creates a massive new revenue stream for IP owners that was previously lost to the traditional used-game market.
* **Consumer Freedom:** Users regain the ability to recoup value from games they have finished playing.

## License Transfer Mechanics
The secondary market does not require transferring large media files.
1. User A lists their Sovereign License token on a decentralized marketplace.
2. User B purchases the token.
3. The Distributed Data Contract automatically executes the transaction: taking a small platform fee, routing the programmable royalty to the IP Owner's vault, and transferring the remaining funds to User A.
4. The Sovereign License token is securely transferred to User B's identity vault.
5. User B can now authenticate against the Federated Vault to download the media binaries.

## Preventing Abuse and Fraud (The Local State Flaw)
By utilizing distributed ledger technology, the provenance of the license is fully transparent and mathematically verifiable. It is impossible to duplicate or "double-spend" a license. When User A sells the license, their cryptographic access to download or authenticate the media from the vault is instantly revoked.

However, this introduces a local state flaw: what happens if User A already downloaded the encrypted payload and extracted the decryption keys while online? To prevent unauthorized offline execution, the decryption keys issued by the transient token are bound to a rolling, hardware-attested unique identifier (using native OS secure enclaves like Apple Secure Enclave or Windows TPM) combined with the token-lease expiration model. When the token transitions on-chain to User B, User A's local enclave loses the cryptographic authority to decrypt the runtime environment during the next lease check. While User A could technically keep playing offline until their current lease expires, this is categorized as an **accepted architecture risk**, balancing robust consumer offline access with eventual, cryptographic license enforcement without resorting to intrusive, always-online root-level DRM.
