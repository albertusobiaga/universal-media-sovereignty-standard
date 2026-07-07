# The Publisher Compliance Toolkit (The "Means")

To make compliance an architectural "path of least resistance," the Universal Media Sovereignty Standard (UMSS) provides a standardized API and a set of SDKs. This allows publishers to hook into the UMSS network as a seamless part of their existing CI/CD process, establishing a "Compliance-as-Code" pipeline.

## Strategic Integration: Compliance-as-Code
Publishers are content creators, not ledger architects. The architecture hides the complexity of the ledger and the vault behind a simple SDK (e.g., `umss-sdk-go` or `umss-sdk-node`), abstracting the cryptographic handshake, lease-time generation, and metadata hashing. 

### 1. The CI/CD Hook (The "Source of Truth" Pipeline)
Publishers do not "upload" to the vault manually. The UMSS Manifest Builder acts as a mandatory validation step in their release build pipeline. If the build does not pass manifest validation (ensuring all assets and sub-licenses are present), the binary cannot be cryptographically signed by the HSM. If it isn't signed, the Federated Compliance Gateway rejects it.

### 2. Defining "Technical Adequacy"
The "Federated Compliance Gateway" serves as the gatekeeper for Minimum Viable Compliance. It verifies that the publisher has:
* Generated a valid binary hash.
* Included all required Sub-License components (e.g., third-party engine metadata).
* Successfully encrypted the payload using the protocol's HSM-standard.

## Architectural Components

| Component | Publisher's Problem | Architectural Solution (The "Means") |
| :--- | :--- | :--- |
| **UMSS Manifest Builder** | How to bundle a game/movie for archival? | A CLI/API tool that enforces the "Master Binary Standard," ensuring metadata and assets are correctly formatted. |
| **HSM-Integration SDK** | Fear of leaking raw assets or source code. | A module that enables publishers to sign and encrypt their own binaries within their own secure infrastructure before upload. |
| **Federated Compliance Gateway API** | How to bridge sales to the ledger? | An interface for the publisher's storefront/backend to programmatically mint the "Sovereign License" upon sale. |
| **Compliance Signal Generator** | How to prove compliance to regulators? | A service that maps the publisher's internal build audit logs to the ledger's "Regulatory Status" flag. |

## API Specification (Publisher SDK Interface)

The following endpoints define the service-oriented architecture required for publishers to interact with the UMSS network.

### `uploadManifest()`
Validates and uploads the structured asset manifest to the Federated Compliance Gateway.
* **Input:** `MasterBinaryManifest` (JSON payload containing file structures, localization packs, and sub-license declarations).
* **Process:** Validates the schema against the current UMSS standard.
* **Output:** `Manifest_HashKey` and an authorized upload token for the encrypted binary blob.

### `validateCompliance()`
Generates the cryptographic proof of Technical Adequacy before public release.
* **Input:** `Manifest_HashKey`, `HSM_Signature`, `Geographic_Compliance_Hash`.
* **Process:** The Federated Compliance Gateway verifies that the binary meets all preservation and encryption standards.
* **Output:** `Regulatory_Status` (Boolean / Enum), unlocking the ability to mint licenses.

### `mintLicense()`
Programmatically issues a Sovereign License to a user's Identity Vault upon a verified transaction.
* **Input:** `User_Vault_ZK_Hash`, `Media_Bundle_HashKey`, `Transaction_Receipt`.
* **Process:** Interfaces with the Distributed Data Contract to append the user's rights to the ledger.
* **Output:** `License_HashKey` and the initial transient execution token for immediate user access.
