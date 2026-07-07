# The Regulated Data Vault

To ensure perpetual access without relying on a single nation or corporation, the vault functions as a global, regulated utility. Publishers upload their master binaries here, and storefronts serve merely as retail gateways rather than exclusive file hosts.

## Regulated Custodians & Liability Neutralization
Instead of voluntary participation based on institutional goodwill, hosting nodes operate as **Regulated Data Trusts**. These international institutions are designated as authorized custodians. The architecture handles the legal handshake (authentication/authorization) between these entities and commercial platforms, ensuring that even if a storefront disappears, the data trust maintains the archive as a legal necessity. 
* **Candidate Custodians:** National Libraries (e.g., Library of Congress), Academic Consortiums, and certified infrastructure providers.
* **Federated Compliance Gateway:** Before a node is permitted to participate in the vault, it must pass through the Compliance Gateway. Crucially, this is federated—multiple, independent, certified compliance nodes process validation requests, not a single monolithic gateway, verifying the node's Technical Adequacy and operational integrity.

## The Phase-in Problem (Transition Risk)
Transitioning from the current "Distributor Bottleneck" to a "Mandated Utility" requires a 3-tier roadmap:
1. **Phase 1 (Voluntary):** Economic incentives drive initial adoption via the Preservation Tax and reduced CDN overhead for publishers. To mitigate the "first-mover disadvantage," early adopters are offered Compliance Incentives—publishers who integrate UMSS early receive a lower Preservation Tax rate and prioritized access to premium "Trusted" custodial vaults, establishing an immediate economic rationale before mandates take effect.
2. **Phase 2 (Hybrid):** Pilot programs launch alongside national libraries establishing the technical rails.
3. **Phase 3 (Legislated):** Full adoption of the Universal Media Sovereignty Standard (UMSS) into law as the mandatory "Source of Truth" for IP preservation.

## Technical Execution & Component Architecture
The Regulated Data Vault is not just a storage pool; it requires robust oversight capabilities. The following components are integrated for legislative value:
* **Regulatory Indexer:** An off-chain aggregator of the ledger state that enables real-time BI reporting for regulators.
* **Integrity Monitor:** A continuous audit of binary hashes that guarantees content has not been tampered with.
* **Compliance API:** A standardized interface for legal queries, reducing administrative friction for oversight bodies.

## The Binary Standard & Execution Rights
A critical legal distinction: the Sovereign License (a Legal Contract) controls *execution and decryption rights*, not physical file deletion.
* **The Master Binary Standard:** For a legislative mandate to be effective, there must be an industry-standardized Manifest Format. This strict schema definition ensures the minimum viable content (e.g., all game assets, necessary metadata, documentation) is uploaded, preventing publishers from stripping content to satisfy legal requirements superficially.
* **Hardware Security Module (HSM) Integration:** Because this is national infrastructure, the master binary is never exposed in the clear during transit or storage. Hardware-attested unique identifiers and HSM integration are strict system requirements for all node operators.
* **Transient Authentication & Offline Leases:** The ledger issues a transient, client-side execution token containing the decryption keys. To solve the offline-execution paradox, this token includes a time-bound lease (e.g., a 14-day cryptographic ticket). This allows for offline execution, requiring the client to silently re-verify ownership against the ledger at designated intervals to extend the lease. Lease durations can be dynamically tailored; for example, a dedicated e-book reader or a living room console might receive extended offline leases, whereas a PC client might require more frequent verifications.
* **Solving the Archival Paradox:** This solves the primary legal hurdle for node operators. National libraries can legally host the encrypted data indefinitely without violating publisher distribution rights, because the network enforces access dynamically at the ledger level.
