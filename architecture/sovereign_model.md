# The Sovereign Model

## Storefront Agnosticism
Digital contracts are recognized universally. If the original purchasing storefront closes, the license remains valid. Any compliant storefront, or even a standalone open-source client, can authenticate the identity vault against the federated vault to initiate the download. The identity vault acts as the user's localized signing authority, managing cryptographic keys to prove ownership without relying on a centralized authentication server.

## Zero-Knowledge Privacy & Conditional Auditing
Because a distributed ledger relies on public consensus for auditing, exposing a user's entire purchase history creates massive data compliance liabilities. By utilizing **Zero-Knowledge Proofs (zk-SNARKs)** to shield the underlying transaction logic, the system protects user data while maintaining auditability.
* **Mechanical Explanation:** When a user requests a download, their client generates a mathematical puzzle that can only be solved if they hold the correct license keys. The network verifies the solution is correct, proving ownership, without ever seeing the user's name, vault address, or what other media they own.
* **Conditional Privacy:** The default state is private, but the protocol supports a "Regulatory View Key" for specific entities (e.g., a neutral inter-governmental body). This permits the auditing of aggregated license volume and compliance data (ensuring the publisher is meeting tax or legal obligations) without exposing individual user identities.

## Federated Account Recovery
Losing a seed phrase shouldn't mean losing thousands of dollars in media. The identity vault utilizes a decentralized recovery mechanism linked to traditional profiles. If access is lost, authenticating through a threshold of associated centralized accounts (e.g., Steam + PSN + Email) can reconstruct the vault access keys.

## Composite Licensing (Sub-Licenses)
Modern media is highly complex. A video game is not just code; it contains licensed music, third-party software engines (e.g., Unreal Engine), and sometimes licensed IP (e.g., FIFA or Marvel characters). 

When a Sovereign License is minted, it grants the user the right to access the **compiled package** within the specific context of that product, representing the exact release strategy the publisher chose.
* **Contextual Use:** The user is licensed to listen to a specific musical composition (e.g., a licensed track) *only* within the context of playing that specific game or watching that specific movie. 
* **Immutable Snapshot:** Because the vault stores the immutable master binary, the sub-licenses are conceptually "frozen in time" for existing owners. Even if the publisher's contract with the music label expires for *future* sales, the existing Sovereign License holders retain access to the original compilation, exactly as it was when the physical era permitted.
* **Release Bundles & Platform Versions:** The license refers to the specific bundle released. If the publisher publishes a distinctive copy per different language, you acquire access to such copy. If they release a single software that bundles multiple languages, that is what you get access to. Furthermore, if the copy is for a specific system (e.g., PS3), the license does not grant you access to the PS4 or Xbox 360 versions. The developer has made efforts to create the content to be executed in different systems and they retain the right to choose how they license it, the same way they have always done.

## Data Schema: The Sovereign License (Data Vault 2.0 Paradigm)
Instead of flat, monolithic files, the architecture utilizes a normalized, relational logic model separating Identity, Context, and State. The following SQL represents pseudocode for the on-chain state logic, conceptualized through a Data Vault 2.0 paradigm to isolate core business keys from mutable attributes, preventing cascading data failures during protocol upgrades.

```sql
-- HUB: Core Identity (Immutable entity reference)
CREATE TABLE Hub_License (
    License_HashKey UUID PRIMARY KEY, -- Deterministic hash of the purchase event
    IP_Owner_ID VARCHAR(255),
    Owner_Vault_ZK_Hash VARCHAR(255), -- Zero-Knowledge shielded identity
    Geographic_Compliance_Hash VARCHAR(255), -- Jurisdictional Metadata Header
    LoadDate TIMESTAMP
);

-- LINK: Relationships & Context (Connecting identity to specific media bundles and sub-licenses)
CREATE TABLE Link_Contextual_Entitlements (
    Link_HashKey UUID PRIMARY KEY,
    License_HashKey UUID REFERENCES Hub_License,
    Media_Bundle_HashKey UUID, -- Maps to the specific language/platform release strategy
    Sub_License_HashKey UUID, -- Tracks licensed music/third-party engines bound to this context
    LoadDate TIMESTAMP
);

-- SATELLITE: Mutable State & Versions (Descriptive attributes that may evolve)
CREATE TABLE Sat_Version_History (
    License_HashKey UUID REFERENCES Hub_License,
    LoadDate TIMESTAMP,
    Vault_URI VARCHAR(255), -- e.g., Regulated Data Vault URI
    Binary_Hash VARCHAR(255), -- sha256 checksum for execution verification
    Regulatory_Status VARCHAR(50), -- Programmatic Compliance Signal flag
    Legal_State_Version VARCHAR(255), -- Tracks the specific jurisdictional policy version applied at this LoadDate
    PRIMARY KEY (License_HashKey, LoadDate)
);
```

*Note: For architectural completeness, this schema represents the **Universal Model for Digital Ownership**. The `Media_Bundle_HashKey` and `Sub_License_HashKey` fields map directly to distinct `Hub_Media_Product` (defining the specific game/platform SKU) and `Hub_IP_Component` (defining the specific music track or engine license) tables. Furthermore, the `Geographic_Compliance_Hash` dynamically restricts or permits node access based on cross-border residency laws (e.g., GDPR in the EU vs. Copyright Term Extension Act in the US). International law is not static; to address **Residency Hash Collisions**, the `Sat_Version_History` table tracks `Legal_State_Version` alongside the binary version. When a country updates its laws (e.g., from `Legal_State_Version: 2024.1` to `2026.1`), a new `LoadDate` entry is appended to legacy licenses. This triggers an automatic, non-destructive state update—the schema clearly versions the legal state without disrupting the core identity or requiring any user-side "re-keying."*
