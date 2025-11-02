# Felicia Kelley — Data & Calculations Archive

> **GitHub Version** — ready for repository use. Replace `<<PLACEHOLDER_...>>` with your data locally.  
> Sensitive data should **never** be committed unencrypted.

---

## Table of Contents

- [Metadata](#metadata)  
- [Personal Identifiers & Signature](#personal-identifiers--signature)  
- [Blockchain Data (by protocol)](#blockchain-data-by-protocol)  
- [Cipher Layers & Equations](#cipher-layers--equations)  
- [Wallets & Signing Templates](#wallets--signing-templates)  
- [Signed Messages JSON Template](#signed-messages-json-template)  
- [MD5 / Hashing Examples & Workflow](#md5--hashing-examples--workflow)  
- [Data Maps & Processing Pipelines](#data-maps--processing-pipelines)  
- [Notes & Observations](#notes--observations)  
- [Future Integration / Export Instructions](#future-integration--export-instructions)  
- [Security & Storage Recommendations](#security--storage-recommendations)

---

## Metadata

| Field | Value |
|-------|-------|
| Document created | `<<DATE_CREATED_YYYY-MM-DD>>` |
| Compiled from | Past conversation logs / personal notes |
| Owner | `Felicia Ann Kelley` |

---

## Personal Identifiers & Signature

**Signature Phrase**


---

## Blockchain Data (by protocol)

<details>
<summary>Bitcoin</summary>

- **Addresses (list / masked)**:
  - `<<PLACEHOLDER_BTC_ADDRESS_1>>`  
  - `<<PLACEHOLDER_BTC_ADDRESS_2>>`

- **TXIDs**:
  - `<<PLACEHOLDER_BTC_TXID_1>>`  
  - `<<PLACEHOLDER_BTC_TXID_2>>`

- **Notes**: `<<PLACEHOLDER_BTC_NOTES>>`

</details>

<details>
<summary>Dogecoin</summary>

- **Addresses**: `<<PLACEHOLDER_DOGE_ADDRESS>>`  
- **TXIDs / Blocks**: `<<PLACEHOLDER_DOGE_TXID_OR_BLOCK>>`  
- **Notes**: `<<PLACEHOLDER_DOGE_NOTES>>`

</details>

<details>
<summary>Ethereum / ERC-20 / TRC-20</summary>

- **Addresses**: `<<PLACEHOLDER_ETH_ADDRESS>>`  
- **Tx / Contract Hashes**: `<<PLACEHOLDER_ETH_TX_OR_CONTRACT_HASH>>`  
- **Notes**: `<<PLACEHOLDER_ETH_NOTES>>`

</details>

<details>
<summary>Other Protocols (Litecoin, Dash, BSV, BTG, Stratis, Lisk, XRP/XLM)</summary>

- Address: `<<PLACEHOLDER_ADDRESS>>`  
- TXID: `<<PLACEHOLDER_TXID>>`  
- Notes: `<<PLACEHOLDER_NOTES>>`

</details>

---

## Cipher Layers & Equations

<details>
<summary>Layers & Transforms</summary>

- `ChaCha20` : `<<PLACEHOLDER_NOTE_CHA_CHA>>`  
- `Kandan` : `<<PLACEHOLDER_NOTE_KANDAN>>`  
- `Harmony` : `<<PLACEHOLDER_NOTE_HARMONY>>`  
- `Little-endian` : `<<PLACEHOLDER_LE_NOTE>>`  
- `Noir / Eclipse map` : `<<PLACEHOLDER_NOIR_NOTE>>`

</details>

<details>
<summary>Example Equations</summary>

```text
Equation 1: (√256)^(8/16) = <<PLACEHOLDER_RESULT>>
TXID_hash = SHA256(address + mempool_data + greenfield + uncle_block)
Noir_hash = ChaCha20(LittleEndian(EclipseMap(TXID_hash)))