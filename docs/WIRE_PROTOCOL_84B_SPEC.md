# Beacon84 84-Byte v2 Zero-Trust Wire Protocol Specification

**Status:** Open Specification (Apache-2.0)  
**Frame Size:** Fixed **84 bytes** (`big-endian` network byte order)  
**Design Goal:** Fit a complete, privacy-preserving SOS/check-in packet inside degraded RF links and compact `BLE 5.0 Extended Advertising` / `Wi-Fi Aware` frames while allowing **untrusted intermediate relays** to increment `hop_count` without decryption keys.

---

## 1. Byte Layout (`0..83`, Total = 84 Bytes)

| Field | Offset | Size | Encoding | Cleartext / Encrypted | Authenticated by MAC? | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `version_flags` | `0` | `1 B` | `uint8` | Cleartext | **Yes** | High nibble: protocol version (`0x2` = v2); Low nibble: urgency enum (`0=SAFE`, `1=NEED_HELP`, `2=INJURED`, `3=TRAPPED`) |
| `ephemeral_sender_id` | `1..8` | `8 B` | `uint64` | Cleartext | **Yes** | Rotating CSPRNG pseudonymous sender ID (prevents persistent tracking via local BLE scans) |
| `battery_hops` | `9` | `1 B` | `uint8` | Cleartext | **Partial (`0xF0` mask)** | High nibble: battery bucket (`0..15`, mapped from `0..100%`); Low nibble: mutable `hop_count` (`0..15`) |
| `timestamp_sec` | `10..13` | `4 B` | `uint32` | Cleartext | **Yes** | UTC epoch seconds for replay protection & freshness validation |
| `ciphertext_54` | `14..67` | `54 B` | bytes | **Encrypted** | **Yes** | Encrypted `>ii46s` plaintext (`lat_e7`, `lon_e7`, UTF-8 medical/status note padded/truncated to 46 B) |
| `auth_mac` | `68..83` | `16 B` | bytes | Auth Tag | — | Truncated `HMAC-SHA256` (first 16 bytes) |

### Plaintext Payload (`>ii46s`, 54 Bytes Inside `ciphertext_54`)

| Inner Field | Offset | Size | Type | Range / Unit |
| :--- | :---: | :---: | :---: | :--- |
| `lat_e7` | `0..3` | `4 B` | `int32` | WGS84 Latitude × `10^7` (≈1.1 cm resolution) |
| `lon_e7` | `4..7` | `4 B` | `int32` | WGS84 Longitude × `10^7` |
| `note_utf8` | `8..53` | `46 B` | UTF-8 | Short emergency/medical note (null-padded, truncated safely on UTF-8 codepoint boundary) |

---

## 2. Canonical Encrypt-then-MAC Invariant (Hop Increment Without Keys)

Intermediate relays forward packets without holding any decryption or authentication key. To let a relay increment `hop_count` without breaking the sender's `HMAC-SHA256` tag:

1. **Key Separation:** Derive two domain-separated subkeys from the master secret:
   - `K_enc = SHA256(master_key || "Beacon84-v2-ENC")`
   - `K_mac = SHA256(master_key || "Beacon84-v2-MAC")`
2. **Encryption (CTR-SHA256 prototype profile):**
   - Nonce context = `version_flags (1B) || ephemeral_sender_id (8B) || timestamp_sec (4B)` (13 bytes).
   - Generate 54-byte keystream via `SHA256(K_enc || nonce || block_index_u8)` for blocks `0` and `1` (truncated to 54 B).
   - `ciphertext_54 = plaintext_54 XOR keystream_54`.
3. **Canonical MAC Input (68 bytes):**
   - Copy bytes `0..67` (`header_14 || ciphertext_54`).
   - **Mask off mutable hop nibble:** `canonical[9] = raw[9] & 0xF0`.
   - `auth_mac = HMAC-SHA256(K_mac, canonical)[0:16]`.
4. **Untrusted Relay Operation:**
   - Read `hop = raw[9] & 0x0F`. If `hop < 15`, write `raw[9] = (raw[9] & 0xF0) | (hop + 1)`.
   - Forward unchanged bytes `0..8` and `10..83`.
5. **Receiver Verification Order (Strict Encrypt-then-MAC):**
   - Check packet length `== 84` and version nibble `== 2`.
   - Recompute `auth_mac` over `canonical` (`raw[9] & 0xF0`) and verify with **constant-time comparison**.
   - **If MAC fails, drop immediately without decrypting.**
   - Check `timestamp_sec` against acceptable freshness window (reject stale/future replay attacks).
   - Deduplicate by `(ephemeral_sender_id, timestamp_sec, auth_mac)`.
   - Only then decrypt `ciphertext_54`.

---

## 3. Production Asymmetric Upgrade Profile

The prototype uses symmetric domain-separated subkeys to prove cross-platform byte interoperability. For global OS-scale deployment, **the exact same 84-byte framing and `raw[9] & 0xF0` invariant** upgrades to public-key cryptography:

- **Key Agreement & AEAD:** `X25519` ephemeral-static key exchange against the official crisis cloud public key + `HKDF-SHA256` + `ChaCha20-Poly1305` / `AES-256-GCM` (AAD = `canonical[0..13]` with `raw[9] & 0xF0`).
- **Anti-Spam / Sybil Resistance:** Attach rate-limited hardware attestation tokens (`Play Integrity` / KeyMint) at the gateway batch layer rather than per-hop inside the 84-byte air frame.
- **DTN Buffer Expiry:** Cache undelivered frames for a bounded TTL (e.g., 72 hours) with urgency-first eviction (`TRAPPED` > `INJURED` > `NEED_HELP` > `SAFE`).

---

## 4. Deterministic Golden Test Vectors

Cross-platform implementers (Kotlin, Swift, Rust, C, Python, JavaScript) can validate their encoder, untrusted relay hop-increment logic, and Encrypt-then-MAC rejection path against the published golden vectors in [`../test-vectors/beacon84_v2_vectors.json`](../test-vectors/beacon84_v2_vectors.json).

The vector file covers:
1. **`trapped_istanbul_hop0_to_hop3`** — `TRAPPED` (`urgency=3`) frame forwarded across 3 untrusted relays while preserving the exact 16-byte `auth_mac`.
2. **`safe_utf8_tr_hop0_to_hop1`** — `SAFE` (`urgency=0`) check-in containing multi-byte Turkish UTF-8 characters (`GÜVENDEYİM - AİLE İYİ`) forwarded by 1 relay.
3. **`tamper_ciphertext_bitflip_negative`** — Vector 1 with byte index `20` XOR `0x01`; compliant receivers must fail constant-time MAC verification and drop without decrypting.
