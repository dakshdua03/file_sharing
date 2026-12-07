# Secure University File Sharing System

A secure academic file-sharing system built for university workflows (professors, students, and scholars) featuring **AES-256-GCM authenticated encryption**, **RSA-2048 (OAEP) envelope key wrapping**, **time-restricted access & instant revocation**, **IPFS content-addressed storage (CIDs)**, and a **SHA-256 hash-chained tamper-evident audit log**.

---

## Project Overview

Ordinary cloud links (such as a standard Google Drive URL) grant permanent, identity-blind access and expose plaintext files to centralized storage providers. This project addresses those risks across two semesters:

### Semester 1 — Foundations, Design & Working Baseline (Current MVP)
- **Research & Engineering Documentation:** Literature review (combining cloud CP-ABE schemes and IPFS/blockchain time-restricted sharing), Scope, Feasibility Study, IEEE 830 SRS, and Architecture/Design documentation in [`Study/`](Study/00-Start-Here.md).
- **Working FastAPI + SQLite + Web UI Prototype (`mvp/`):**
  1. **Role-Based Users & Keypairs (`POST /users`):** Registers users (`professor`, `student`, `admin`) and generates a 2048-bit RSA keypair per user.
  2. **Authenticated Bulk Encryption (`POST /upload`):** Generates a fresh 256-bit symmetric key $K_c$ and 96-bit nonce per upload, encrypts files using **AES-256-GCM** (producing ciphertext + 16-byte authentication tag), and wraps $K_c$ with the owner's RSA public key.
  3. **Hybrid Envelope Sharing (`POST /share`):** Unwraps $K_c$ using the owner's private key and re-wraps it with the recipient's RSA public key—without ever re-encrypting bulk ciphertexts.
  4. **Time-Restricted Access & Instant Revocation (`POST /revoke`):** Enforces UTC `expires_at` timestamps and immediate owner revocation (`revoked = 1`), returning HTTP `403 Forbidden` once expired or revoked.
  5. **IPFS Content Addressing (`mvp/ipfs.py`):** Generates deterministic `bafybei...` CID identifiers over encrypted payloads, caches ciphertexts locally by CID (`mvp/storage/ipfs/`), and supports remote pinning via Pinata when `PINATA_JWT` is set.
  6. **Tamper-Evident Audit Log (`GET /audit/logs`, `GET /audit/verify`):** Records every registration, upload, share, grant, denial, and revocation in an append-only SQLite chain where each row hashes its fields together with `prev_hash`.

### Semester 2 — Advanced Research Features (Planned)
- Upgrade 1-to-1 RSA key wrapping to **Ciphertext-Policy Attribute-Based Encryption (CP-ABE)**, add **cryptographic revocation** and **digital signatures**, deploy **Ethereum Solidity smart contracts** (Hardhat/Sepolia) for decentralized on-chain access control and auditing, and benchmark latency and gas overhead.

---

## Architecture Flow

```text
Professor (Owner)
   ├─► POST /users         ──► Generates RSA-2048 keypair (public + private)
   ├─► POST /upload        ──► AES-256-GCM encrypts file with random key Kc + 96-bit nonce
   │                           ├─► Stores ciphertext by CID (mvp/ipfs.py) ──► ipfs_cid
   │                           └─► Wraps Kc with Owner's RSA public key (RSA-OAEP)
   │
   ├─► POST /share         ──► Unwraps Kc (Owner private key) ──► Re-wraps Kc for Student
   │                           (Bulk ciphertext on IPFS is NEVER re-encrypted)
   └─► POST /revoke        ──► Sets revoked = 1 immediately for that recipient

Student (Recipient)
   └─► GET /download/{id}  ──► Checks: 1) Share exists? 2) Not revoked? 3) Now < expires_at?
                               ├─► Unwraps Kc with Student's RSA private key
                               ├─► Fetches ciphertext from IPFS store by CID
                               └─► Decrypts AES-256-GCM (InvalidTag catches tampering)

Every Action (Success or Denied)
   └─► audit_logs (SQLite) ──► SHA-256 hash chain: entry_hash = SHA256(... | prev_hash)
       GET /audit/verify   ──► Traverses chain from genesis hash to verify integrity
```

---

## How IPFS Peer-to-Peer Works in This Project

- **Concept (Real P2P IPFS):** Instead of location URLs (`https://...`), IPFS addresses files by content hash (**CID**). Files are split into chunks in a **Merkle DAG**, located across peers via a **Distributed Hash Table (DHT)**, fetched via **Bitswap**, and kept persistent via **Pinning** (e.g., Pinata or Kubo nodes). Because IPFS is public, files **must** be encrypted beforehand so no peer holding the ciphertext can read the plaintext.
- **Semester 1 Implementation (`mvp/ipfs.py`):**
  - Default offline mode computes the deterministic `bafybei...` CID over the AES-GCM ciphertext and stores one local copy at `mvp/storage/ipfs/<cid>.enc` (so demos work without running a local IPFS daemon).
  - If `PINATA_JWT` is set in your environment, `upload_encrypted()` also pins the ciphertext remotely to Pinata's distributed IPFS nodes (`https://api.pinata.cloud/pinning/pinFileToIPFS`).

---

## Repository Structure & Git Slice Branches

| Branch | Slice | Feature Added | Key Files |
| :--- | :---: | :--- | :--- |
| `slice-1-baseline` | 1 | Plain FastAPI + SQLite upload/download | `mvp/main.py`, `mvp/db.py`, `mvp/requirements.txt` |
| `slice-2-encryption` | 2 | AES-256-GCM encryption & tamper check | `mvp/crypto.py`, `mvp/test_slice2.py` |
| `slice-3-key-wrapping` | 3 | Users, RSA-2048 keypairs & envelope sharing | `mvp/test_slice3.py`, `mvp/demo_runner.py` |
| `slice-4-expiry-revocation` | 4 | Time-based expiry (`expires_at`) & `POST /revoke` | `mvp/test_slice4.py` |
| `slice-5-audit-log` | 5 | SHA-256 hash-chained audit log & `/audit/verify` | `mvp/test_slice5.py` |
| `slice-6-ipfs-ui` | 6 | IPFS CID storage (`mvp/ipfs.py`) + Web Dashboard | `mvp/ipfs.py`, `mvp/templates/index.html` |

---

## Terminal Commands Reference

Run commands from the project root (`/home/dakshdua/UOH/Project`) unless noted otherwise.

### 1. Start the Web App & Dashboard (Slice 6)
```bash
# From project root:
.venv/bin/python -m uvicorn --app-dir mvp main:app --reload --port 8000

# Or if you are inside mvp/:
../.venv/bin/python -m uvicorn main:app --reload --port 8000
```
Open in browser:
- **Web Dashboard:** `http://127.0.0.1:8000/`
- **Swagger API Docs:** `http://127.0.0.1:8000/docs`

*(Optional)* Enable remote Pinata pinning before starting `uvicorn`:
```bash
export PINATA_JWT="your_pinata_jwt_here"
```

### 2. Run Offline Crypto Unit Tests (No server needed)
```bash
.venv/bin/python mvp/test_slice2.py
.venv/bin/python mvp/test_slice3.py
```

### 3. Run Live End-to-End API Tests (Second terminal while `uvicorn` runs)
```bash
python3 mvp/demo_runner.py
python3 mvp/test_slice4.py
python3 mvp/test_slice5.py
```

### 4. Quick `curl` Inspection Commands
```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/users
curl http://127.0.0.1:8000/files
curl http://127.0.0.1:8000/audit/logs
curl http://127.0.0.1:8000/audit/verify
```

### 5. Run the Hands-On Cryptography Lab (`Study/Lab/`)
```bash
./Study/Lab/run_all.sh
# Or individually:
python3 Study/Lab/01_symmetric_and_hash.py
python3 Study/Lab/02_rsa_keys.py
python3 Study/Lab/03_ecdsa_and_ecdh.py
python3 Study/Lab/04_envelope_encryption.py
python3 Study/Lab/05_secret_sharing_and_access_polynomial.py
python3 Study/Lab/06_blockchain_and_cid.py
```

### 6. Switch Git Branches & Maintenance
```bash
git branch -a
git checkout slice-6-ipfs-ui
python3 -m py_compile mvp/crypto.py mvp/db.py mvp/ipfs.py mvp/main.py
ls -lh mvp/storage/ mvp/storage/ipfs/

# Reset local SQLite DB & stored ciphertexts (recommended when switching to earlier slice branches):
rm -f mvp/mvp.db mvp/storage/*.enc mvp/storage/ipfs/*.enc
```

---

## Verified Execution Output & Explanation

### Test Summary
1. **`mvp/test_slice2.py`:** `All Slice 2 cryptographic tests passed successfully.` — Confirms AES-256-GCM roundtrip and `InvalidTag` tamper/wrong-key detection.
2. **`mvp/test_slice3.py`:** `All Slice 3 envelope encryption tests passed successfully.` — Confirms RSA-2048 OAEP key wrapping for authorized recipients and rejection of unauthorized unwrapping.
3. **`mvp/demo_runner.py`:** Confirms health (`slice: "6-ipfs-ui"`), user registration, AES-GCM upload (`61B` plaintext → `77B` ciphertext with 16B GCM auth tag), `403` before sharing, `200` byte-identical decrypt after sharing, and `403` for unauthorized intruder Eve.
4. **`mvp/test_slice4.py`:** Confirms past `expires_at` returns `403` (`link_expired`), future `expires_at` returns `200`, and `POST /revoke` immediately switches Charlie's next download to `403` (`access_revoked`).
5. **`mvp/test_slice5.py`:** Verified **35** continuous hash-chained audit rows in `mvp.db` (Seq 1–8 from prior UI usage, Seq 9–16 from `demo_runner.py`, Seq 17–26 from `test_slice4.py`, Seq 27–35 from `test_slice5.py`).

### `/audit/verify` Response Snapshot
```json
{
  "status": "VALID",
  "total_entries": 35,
  "latest_hash": "6515b12211006d67b1f1675e31b85921e608b72cba2436926386527f645dd38a",
  "message": "Audit chain is 100% cryptographically intact."
}
```

### `/users` Sample Record
```json
{
  "id": "841874de99d74c3cbe0e1f443c4a103b",
  "username": "Daksh",
  "role": "student",
  "public_key_pem": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAp+Afg2ltJZhcCP5kxX5N\nvU7bNrFf6bSV20opszjjkTPAdumJpBljHlZvcn+LDUOqMFLWMOaKEsXltRLsImRB\nZwcXmG2OhEklajwYtyJIuDIgO9JRVLeU8AuXHk/AZxHXBIjNCdjgu3I5BJPyzaxj\n9PGMKxArvTlHxwu8ORp5PkBcL9/OjpPaYs9cAB7W7f2gnp54Ix0gW0bnDs5CWHKY\nuBWV4123TgnVXOr3GG6uu9hxlDh7A08SrCsMSI6vmaGanF6v7HFA1tLCL1MY4rbO\nxQiGTxukJXMZkwZicTTjqq1tBJ7mk0FiAXmR9cY3e9Be+zE/oGHdPp3Nj2g60itZ\nzwIDAQAB\n-----END PUBLIC KEY-----\n",
  "created_at": "2026-12-02T18:16:37.599612+00:00"
}
```

### `/files` Snapshot (Encrypted Storage with 16-Byte GCM Tag Overhead)
Notice every ciphertext is `plaintext_size + 16` bytes (the AES-GCM authentication tag), stored in `mvp/storage/ipfs/<ipfs_cid>.enc`:

```json
[
  {
    "id": "067d90b1347b42b5b9b15db81433d1c7",
    "owner_id": "9b2eeca675bb4dc099327a9e6c4c2cea",
    "owner_name": "prof_93a764",
    "original_name": "thesis.pdf",
    "content_type": "text/plain",
    "plaintext_size": 28,
    "ciphertext_size": 44,
    "ipfs_cid": "bafybei0bfadfb2a7cddf4cd4a4a421129ff72f3a5a4f516de76347",
    "created_at": "2026-12-07T05:27:56.238562+00:00"
  },
  {
    "id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "owner_id": "ea74450980f24b5abf7ae52cacad5032",
    "owner_name": "prof_181f6b",
    "original_name": "solution.txt",
    "content_type": "text/plain",
    "plaintext_size": 51,
    "ciphertext_size": 67,
    "ipfs_cid": "bafybei972419dab0ff42a4b58e1a19e839a23f94efad7c375ad8e7",
    "created_at": "2026-12-07T05:27:44.136873+00:00"
  },
  {
    "id": "ff514b8bf85a4a01845904797f5d38e5",
    "owner_id": "89bb0a50af6240469a66ba5d90123c87",
    "owner_name": "alice_92e5f0",
    "original_name": "exam_paper.txt",
    "content_type": "text/plain",
    "plaintext_size": 61,
    "ciphertext_size": 77,
    "ipfs_cid": "bafybeiaf3163562332d744229d964b1dd2e917e382a1ad90eac204",
    "created_at": "2026-12-07T05:27:18.278105+00:00"
  },
  {
    "id": "8ba2626204ba458f824bd49e1e0f53d6",
    "owner_id": "841874de99d74c3cbe0e1f443c4a103b",
    "owner_name": "Daksh",
    "original_name": "LMS_Structure_Chart_Transaction.png",
    "content_type": "image/png",
    "plaintext_size": 461748,
    "ciphertext_size": 461764,
    "ipfs_cid": "bafybei56472dbf26f787bd74876d63e4c31a50f30a4bcd0c578042",
    "created_at": "2026-12-02T18:16:42.285111+00:00"
  }
]
```

### `/audit/logs` Complete Verified Hash Chain (Entries 1–35)

```json
[
  {
    "sequence_id": 1,
    "timestamp": "2026-12-02T18:16:37.599612+00:00",
    "user_id": "841874de99d74c3cbe0e1f443c4a103b",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=Daksh, role=student",
    "prev_hash": "0000000000000000000000000000000000000000000000000000000000000000",
    "entry_hash": "54b5091f04d0907fdcbcef5d99e54d948bf50c417011eb9e8b230dbfb1af2c94"
  },
  {
    "sequence_id": 2,
    "timestamp": "2026-12-02T18:16:42.285111+00:00",
    "user_id": "841874de99d74c3cbe0e1f443c4a103b",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "FILE_UPLOADED_TO_IPFS",
    "details": "filename=LMS_Structure_Chart_Transaction.png, cid=bafybei56472dbf26f787bd74876d63e4c31a50f30a4bcd0c578042",
    "prev_hash": "54b5091f04d0907fdcbcef5d99e54d948bf50c417011eb9e8b230dbfb1af2c94",
    "entry_hash": "9305c9def0b88c747df5c3aeca3adf8680495eacf598a5fe14fc45d7b31965ed"
  },
  {
    "sequence_id": 3,
    "timestamp": "2026-12-02T18:17:17.047256+00:00",
    "user_id": "c482f8e6b35d4a08816ec1e3f1367a26",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=Harsh, role=student",
    "prev_hash": "9305c9def0b88c747df5c3aeca3adf8680495eacf598a5fe14fc45d7b31965ed",
    "entry_hash": "157dbe11db4b868ac325c32c8f6b1ef24918d5d57062d970c1b83ee567c40ee3"
  },
  {
    "sequence_id": 4,
    "timestamp": "2026-12-02T18:18:18.151500+00:00",
    "user_id": "c482f8e6b35d4a08816ec1e3f1367a26",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "DOWNLOAD_DENIED",
    "details": "not_authorized",
    "prev_hash": "157dbe11db4b868ac325c32c8f6b1ef24918d5d57062d970c1b83ee567c40ee3",
    "entry_hash": "a16de821e38e0ee23e9dedaed7a619a4eb7547c861364b46e8c214d8c5689ad2"
  },
  {
    "sequence_id": 5,
    "timestamp": "2026-12-02T18:18:29.919134+00:00",
    "user_id": "841874de99d74c3cbe0e1f443c4a103b",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybei56472dbf26f787bd74876d63e4c31a50f30a4bcd0c578042",
    "prev_hash": "a16de821e38e0ee23e9dedaed7a619a4eb7547c861364b46e8c214d8c5689ad2",
    "entry_hash": "94fc8db57ffd7d95b78dff782881b2ad08fcc651b21e93c795d4232292df534a"
  },
  {
    "sequence_id": 6,
    "timestamp": "2026-12-02T18:20:26.947320+00:00",
    "user_id": "841874de99d74c3cbe0e1f443c4a103b",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "FILE_SHARED",
    "details": "recipient_id=c482f8e6b35d4a08816ec1e3f1367a26, expires_at=2026-12-03T18:16:00+00:00",
    "prev_hash": "94fc8db57ffd7d95b78dff782881b2ad08fcc651b21e93c795d4232292df534a",
    "entry_hash": "2a8e52d3e654457beb85e74230a9a22f7298107b5be69d0bb60479d6e1bd8370"
  },
  {
    "sequence_id": 7,
    "timestamp": "2026-12-02T18:20:48.389302+00:00",
    "user_id": "c482f8e6b35d4a08816ec1e3f1367a26",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybei56472dbf26f787bd74876d63e4c31a50f30a4bcd0c578042",
    "prev_hash": "2a8e52d3e654457beb85e74230a9a22f7298107b5be69d0bb60479d6e1bd8370",
    "entry_hash": "1adeff2922ce46cd9a7901917de7764604cc9c051412e912f5390db1ef67ff1a"
  },
  {
    "sequence_id": 8,
    "timestamp": "2026-12-02T18:20:51.953447+00:00",
    "user_id": "c482f8e6b35d4a08816ec1e3f1367a26",
    "file_id": "8ba2626204ba458f824bd49e1e0f53d6",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybei56472dbf26f787bd74876d63e4c31a50f30a4bcd0c578042",
    "prev_hash": "1adeff2922ce46cd9a7901917de7764604cc9c051412e912f5390db1ef67ff1a",
    "entry_hash": "7ec776f83f1a6898a32fbcd92d2ce5d5f16ec022e7b3f641a3057c813bb9e713"
  },
  {
    "sequence_id": 9,
    "timestamp": "2026-12-07T05:27:18.036741+00:00",
    "user_id": "89bb0a50af6240469a66ba5d90123c87",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=alice_92e5f0, role=professor",
    "prev_hash": "7ec776f83f1a6898a32fbcd92d2ce5d5f16ec022e7b3f641a3057c813bb9e713",
    "entry_hash": "9047ed65cb64163c7f5aac537a13ad15d942e42ff1d9d8b25911f4b1ffd47aa9"
  },
  {
    "sequence_id": 10,
    "timestamp": "2026-12-07T05:27:18.073412+00:00",
    "user_id": "8a051ae161714aca8a46133a6456d5b3",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=bob_43b103, role=student",
    "prev_hash": "9047ed65cb64163c7f5aac537a13ad15d942e42ff1d9d8b25911f4b1ffd47aa9",
    "entry_hash": "f8a3ac95496bbe17c01d25f0076159e5fdec0a7b8ae4d319446ec13710f01f17"
  },
  {
    "sequence_id": 11,
    "timestamp": "2026-12-07T05:27:18.222706+00:00",
    "user_id": "11945ec7aabd4784972ba63039a441a4",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=eve_85769a, role=intruder",
    "prev_hash": "f8a3ac95496bbe17c01d25f0076159e5fdec0a7b8ae4d319446ec13710f01f17",
    "entry_hash": "73e18f66dd23c0159f5859decb76edc737c4cbc2a65be856b6ec62369457eaa9"
  },
  {
    "sequence_id": 12,
    "timestamp": "2026-12-07T05:27:18.278105+00:00",
    "user_id": "89bb0a50af6240469a66ba5d90123c87",
    "file_id": "ff514b8bf85a4a01845904797f5d38e5",
    "action": "FILE_UPLOADED_TO_IPFS",
    "details": "filename=exam_paper.txt, cid=bafybeiaf3163562332d744229d964b1dd2e917e382a1ad90eac204",
    "prev_hash": "73e18f66dd23c0159f5859decb76edc737c4cbc2a65be856b6ec62369457eaa9",
    "entry_hash": "f45f37de3bc4447b3b183886a9e821f9e2c9826b4a4a65ffd82ede1d1ee55f47"
  },
  {
    "sequence_id": 13,
    "timestamp": "2026-12-07T05:27:18.287116+00:00",
    "user_id": "8a051ae161714aca8a46133a6456d5b3",
    "file_id": "ff514b8bf85a4a01845904797f5d38e5",
    "action": "DOWNLOAD_DENIED",
    "details": "not_authorized",
    "prev_hash": "f45f37de3bc4447b3b183886a9e821f9e2c9826b4a4a65ffd82ede1d1ee55f47",
    "entry_hash": "8bf7edad4df53fe1643baaa79df47ae530cb2269b4699cb56ff7e8469edc6a6e"
  },
  {
    "sequence_id": 14,
    "timestamp": "2026-12-07T05:27:18.408359+00:00",
    "user_id": "89bb0a50af6240469a66ba5d90123c87",
    "file_id": "ff514b8bf85a4a01845904797f5d38e5",
    "action": "FILE_SHARED",
    "details": "recipient_id=8a051ae161714aca8a46133a6456d5b3, expires_at=None",
    "prev_hash": "8bf7edad4df53fe1643baaa79df47ae530cb2269b4699cb56ff7e8469edc6a6e",
    "entry_hash": "f14f2dbfd6a2a6c7c98e1c68451cfe14242ee86f981a56b7747d93942045116d"
  },
  {
    "sequence_id": 15,
    "timestamp": "2026-12-07T05:27:18.418700+00:00",
    "user_id": "8a051ae161714aca8a46133a6456d5b3",
    "file_id": "ff514b8bf85a4a01845904797f5d38e5",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybeiaf3163562332d744229d964b1dd2e917e382a1ad90eac204",
    "prev_hash": "f14f2dbfd6a2a6c7c98e1c68451cfe14242ee86f981a56b7747d93942045116d",
    "entry_hash": "139dfffd577226e379079497bcf7a883244bf928858c4bfb6738d03407399a0e"
  },
  {
    "sequence_id": 16,
    "timestamp": "2026-12-07T05:27:18.512820+00:00",
    "user_id": "11945ec7aabd4784972ba63039a441a4",
    "file_id": "ff514b8bf85a4a01845904797f5d38e5",
    "action": "DOWNLOAD_DENIED",
    "details": "not_authorized",
    "prev_hash": "139dfffd577226e379079497bcf7a883244bf928858c4bfb6738d03407399a0e",
    "entry_hash": "5d5a21db062b8c57b694b010af680fbab79648ab9a2b01f6e364fde79e186eb1"
  },
  {
    "sequence_id": 17,
    "timestamp": "2026-12-07T05:27:43.889255+00:00",
    "user_id": "ea74450980f24b5abf7ae52cacad5032",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=prof_181f6b, role=professor",
    "prev_hash": "5d5a21db062b8c57b694b010af680fbab79648ab9a2b01f6e364fde79e186eb1",
    "entry_hash": "ea7390b545ecdc1b8a4c511bfefd8b26780b6f4fcb5bcb286def2685dae5ea51"
  },
  {
    "sequence_id": 18,
    "timestamp": "2026-12-07T05:27:43.954352+00:00",
    "user_id": "b0997301e96a4870a3594de56b71d44e",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=student_0dc34d, role=student",
    "prev_hash": "ea7390b545ecdc1b8a4c511bfefd8b26780b6f4fcb5bcb286def2685dae5ea51",
    "entry_hash": "93fa4c20e7dbde7db38fd17876bd9279d8d2048d6874847083b5605946a9ebc2"
  },
  {
    "sequence_id": 19,
    "timestamp": "2026-12-07T05:27:44.057822+00:00",
    "user_id": "0914c9a3ac124ad0afa5f09ce66886c7",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=student_142b20, role=student",
    "prev_hash": "93fa4c20e7dbde7db38fd17876bd9279d8d2048d6874847083b5605946a9ebc2",
    "entry_hash": "88790df40216f0e767dc3c68d6e65db574ac395c84a15a40ef0c4ba48235eaaf"
  },
  {
    "sequence_id": 20,
    "timestamp": "2026-12-07T05:27:44.136873+00:00",
    "user_id": "ea74450980f24b5abf7ae52cacad5032",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "FILE_UPLOADED_TO_IPFS",
    "details": "filename=solution.txt, cid=bafybei972419dab0ff42a4b58e1a19e839a23f94efad7c375ad8e7",
    "prev_hash": "88790df40216f0e767dc3c68d6e65db574ac395c84a15a40ef0c4ba48235eaaf",
    "entry_hash": "f59ca796415468ff33d22b343c181594b67652d61c5d1f33f4402d9704baf191"
  },
  {
    "sequence_id": 21,
    "timestamp": "2026-12-07T05:27:44.234148+00:00",
    "user_id": "ea74450980f24b5abf7ae52cacad5032",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "FILE_SHARED",
    "details": "recipient_id=b0997301e96a4870a3594de56b71d44e, expires_at=2026-12-07T05:22:44.142383+00:00",
    "prev_hash": "f59ca796415468ff33d22b343c181594b67652d61c5d1f33f4402d9704baf191",
    "entry_hash": "cb7949e47b41df98f2d7556dcae53ae787b447a8ad4522dcd5dc66b9b428c5e4"
  },
  {
    "sequence_id": 22,
    "timestamp": "2026-12-07T05:27:44.242048+00:00",
    "user_id": "b0997301e96a4870a3594de56b71d44e",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "DOWNLOAD_DENIED",
    "details": "link_expired",
    "prev_hash": "cb7949e47b41df98f2d7556dcae53ae787b447a8ad4522dcd5dc66b9b428c5e4",
    "entry_hash": "5511a38ec384ce2b1b48907bd1bbe1985cd2a5ac6e0c2773b1571b77e23b187f"
  },
  {
    "sequence_id": 23,
    "timestamp": "2026-12-07T05:27:44.351381+00:00",
    "user_id": "ea74450980f24b5abf7ae52cacad5032",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "FILE_SHARED",
    "details": "recipient_id=0914c9a3ac124ad0afa5f09ce66886c7, expires_at=2026-12-07T06:27:44.252080+00:00",
    "prev_hash": "5511a38ec384ce2b1b48907bd1bbe1985cd2a5ac6e0c2773b1571b77e23b187f",
    "entry_hash": "afd9fc1d7ac1dc39905fa7aa1d6e41ba45e8d249792043fdf1c5572c2e91aa21"
  },
  {
    "sequence_id": 24,
    "timestamp": "2026-12-07T05:27:44.358714+00:00",
    "user_id": "0914c9a3ac124ad0afa5f09ce66886c7",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybei972419dab0ff42a4b58e1a19e839a23f94efad7c375ad8e7",
    "prev_hash": "afd9fc1d7ac1dc39905fa7aa1d6e41ba45e8d249792043fdf1c5572c2e91aa21",
    "entry_hash": "886ecba37b395577b1c99f30e1885f909b73031da82a6b0db5ac32a983492604"
  },
  {
    "sequence_id": 25,
    "timestamp": "2026-12-07T05:27:44.453138+00:00",
    "user_id": "ea74450980f24b5abf7ae52cacad5032",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "ACCESS_REVOKED",
    "details": "recipient_id=0914c9a3ac124ad0afa5f09ce66886c7",
    "prev_hash": "886ecba37b395577b1c99f30e1885f909b73031da82a6b0db5ac32a983492604",
    "entry_hash": "72a73a6892fad36cca7582d2415ff84c9d4f7f85c4e4ee7836081142276b2cc8"
  },
  {
    "sequence_id": 26,
    "timestamp": "2026-12-07T05:27:44.459118+00:00",
    "user_id": "0914c9a3ac124ad0afa5f09ce66886c7",
    "file_id": "2db799f1aa6c44bb8c31533be44b0c1b",
    "action": "DOWNLOAD_DENIED",
    "details": "access_revoked",
    "prev_hash": "72a73a6892fad36cca7582d2415ff84c9d4f7f85c4e4ee7836081142276b2cc8",
    "entry_hash": "e74c4ac4741d748a46af3fcbbffb5f434746dd018b047374e1e5af58d8615471"
  },
  {
    "sequence_id": 27,
    "timestamp": "2026-12-07T05:27:55.564346+00:00",
    "user_id": "9b2eeca675bb4dc099327a9e6c4c2cea",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=prof_93a764, role=professor",
    "prev_hash": "e74c4ac4741d748a46af3fcbbffb5f434746dd018b047374e1e5af58d8615471",
    "entry_hash": "2f4b7ca5fd478ad3a5261f31ae9a3fe4c01cce7da883c3d8b4e63b7ec1a95557"
  },
  {
    "sequence_id": 28,
    "timestamp": "2026-12-07T05:27:55.731454+00:00",
    "user_id": "14ef5f582cfc432db010452fe6edcad7",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=student_0da75f, role=student",
    "prev_hash": "2f4b7ca5fd478ad3a5261f31ae9a3fe4c01cce7da883c3d8b4e63b7ec1a95557",
    "entry_hash": "6ecc5f2657771ba7ac751d5495474249beca02e8b06fcc4b24cb19bfd37ab905"
  },
  {
    "sequence_id": 29,
    "timestamp": "2026-12-07T05:27:55.969256+00:00",
    "user_id": "d61eab8141a54472834b935f3e0f1801",
    "file_id": null,
    "action": "USER_REGISTERED",
    "details": "username=intruder_8f418f, role=intruder",
    "prev_hash": "6ecc5f2657771ba7ac751d5495474249beca02e8b06fcc4b24cb19bfd37ab905",
    "entry_hash": "ef50ac02809cf1c3862e4505bddb03a485589cfee85849dbf4f73ae4da2bac81"
  },
  {
    "sequence_id": 30,
    "timestamp": "2026-12-07T05:27:56.238562+00:00",
    "user_id": "9b2eeca675bb4dc099327a9e6c4c2cea",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "FILE_UPLOADED_TO_IPFS",
    "details": "filename=thesis.pdf, cid=bafybei0bfadfb2a7cddf4cd4a4a421129ff72f3a5a4f516de76347",
    "prev_hash": "ef50ac02809cf1c3862e4505bddb03a485589cfee85849dbf4f73ae4da2bac81",
    "entry_hash": "9c6cc21ca767a3d0cf126d48f5931b45a6d55759d6da330faf045342f8387b6d"
  },
  {
    "sequence_id": 31,
    "timestamp": "2026-12-07T05:27:56.258504+00:00",
    "user_id": "d61eab8141a54472834b935f3e0f1801",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "DOWNLOAD_DENIED",
    "details": "not_authorized",
    "prev_hash": "9c6cc21ca767a3d0cf126d48f5931b45a6d55759d6da330faf045342f8387b6d",
    "entry_hash": "72c8edb4b4895ee4f3d554cae3f01c4eda380eadf2b381bab2edaf47799c4ceb"
  },
  {
    "sequence_id": 32,
    "timestamp": "2026-12-07T05:27:56.403719+00:00",
    "user_id": "9b2eeca675bb4dc099327a9e6c4c2cea",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "FILE_SHARED",
    "details": "recipient_id=14ef5f582cfc432db010452fe6edcad7, expires_at=2026-12-09T05:27:56.272257+00:00",
    "prev_hash": "72c8edb4b4895ee4f3d554cae3f01c4eda380eadf2b381bab2edaf47799c4ceb",
    "entry_hash": "95fec0048cdc183453fc04ec04817105765dc02f6f72bddb3221a7beae65276b"
  },
  {
    "sequence_id": 33,
    "timestamp": "2026-12-07T05:27:56.417392+00:00",
    "user_id": "14ef5f582cfc432db010452fe6edcad7",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "DOWNLOAD_GRANTED",
    "details": "ipfs_cid=bafybei0bfadfb2a7cddf4cd4a4a421129ff72f3a5a4f516de76347",
    "prev_hash": "95fec0048cdc183453fc04ec04817105765dc02f6f72bddb3221a7beae65276b",
    "entry_hash": "e70fc235331cf8b34daf49290f3b6fa5f307842cfefce10fa188a458bcb57504"
  },
  {
    "sequence_id": 34,
    "timestamp": "2026-12-07T05:27:56.556965+00:00",
    "user_id": "9b2eeca675bb4dc099327a9e6c4c2cea",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "ACCESS_REVOKED",
    "details": "recipient_id=14ef5f582cfc432db010452fe6edcad7",
    "prev_hash": "e70fc235331cf8b34daf49290f3b6fa5f307842cfefce10fa188a458bcb57504",
    "entry_hash": "387cbb03a2ba6171a7cb52d8ca29d3a77775f2723260ed71a58b1a0150490fc4"
  },
  {
    "sequence_id": 35,
    "timestamp": "2026-12-07T05:27:56.576362+00:00",
    "user_id": "14ef5f582cfc432db010452fe6edcad7",
    "file_id": "067d90b1347b42b5b9b15db81433d1c7",
    "action": "DOWNLOAD_DENIED",
    "details": "access_revoked",
    "prev_hash": "387cbb03a2ba6171a7cb52d8ca29d3a77775f2723260ed71a58b1a0150490fc4",
    "entry_hash": "6515b12211006d67b1f1675e31b85921e608b72cba2436926386527f645dd38a"
  }
]
```
