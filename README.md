# Secure University File Sharing System

> **In plain English:** Normal cloud links (like Google Drive) stay open forever for anyone who sees the link, and the cloud server can read your files. This project fixes both problems: **files are encrypted before storage, shared with an expiry timer, revocable anytime, stored by content fingerprint (IPFS CID), and tracked in a tamper-evident audit log.**

---

## 1. What This Project Solves (30-Second Guide)

Imagine a professor wants to share an exam paper or assignment solution with a student:

| Problem with Normal Cloud Links | How This Project Solves It |
| :--- | :--- |
| Anyone with the URL can open the file forever | Access is tied to a specific user **and can expire automatically** (`expires_at`) |
| The server / storage provider can read the file | Files are locked with **AES-256-GCM** first; storage only ever sees scrambled bytes |
| Sharing with 10 people usually means re-encrypting 10 copies | We only wrap the tiny file key for each recipient (**RSA-2048 envelope encryption**) |
| Hard to cut off access once someone has the link | The owner can click **Revoke** (`POST /revoke`) to block access immediately |
| An admin could quietly delete or edit access history | Every event is linked in a **SHA-256 hash chain** (`/audit/verify` catches edits) |

---

## 2. How It Works Step-by-Step (No Crypto Background Needed)

Think of the system like sending a **locked steel box** with a **small strongbox** for the key:

1. **Register (`POST /users`) — Everyone gets a padlock & private key**
   - When a professor or student signs up, the system creates an **RSA-2048 keypair**: a **public key** (an open padlock anyone can lock things with) and a **private key** (only that user can unlock with it).

2. **Upload (`POST /upload`) — Scramble the file, then save by fingerprint**
   - The system creates a fresh random **AES-256-GCM key ($K_c$)** just for that file and scrambles the file bytes (adding a **16-byte integrity tag** so even a 1-bit edit is detected).
   - That scrambled file is saved in IPFS storage under its cryptographic fingerprint (**CID**, e.g. `bafybei...`).
   - The small AES key $K_c$ is locked using the **owner's public key** and saved in SQLite—**the raw key is never saved in plaintext**.

3. **Share (`POST /share`) — Pass the key with a deadline**
   - To share with a student, the owner unlocks $K_c$ with their private key and re-locks a copy of $K_c$ with the **student's public key**, along with an optional expiry date/time (`expires_at`).
   - The big encrypted file on IPFS is **never touched or re-encrypted**.

4. **Download (`GET /download/{file_id}`) — Three security gates**
   - Before decrypting, the backend checks:
     1. Does this user have a share entry? *(If not → `403 Forbidden`)*
     2. Has access been revoked (`revoked == 0`)? *(If revoked → `403 Forbidden`)*
     3. Is the current UTC time before `expires_at`? *(If expired → `403 Forbidden`)*
   - If all three pass, the student's private key unwraps $K_c$, fetches the ciphertext from IPFS by CID, verifies the 16-byte GCM tag, and returns the original file.

5. **Audit Log (`GET /audit/logs` & `GET /audit/verify`) — An uneditable notebook**
   - Every action (`USER_REGISTERED`, `FILE_UPLOADED_TO_IPFS`, `FILE_SHARED`, `DOWNLOAD_GRANTED`, `DOWNLOAD_DENIED`, `ACCESS_REVOKED`) gets its own SHA-256 fingerprint computed from the event **plus the previous event's fingerprint (`prev_hash`)**.
   - Changing or deleting any past row breaks every hash after it, which `/audit/verify` catches immediately.

---

## 3. How IPFS Works Here (Peer-to-Peer vs. Semester 1 Demo)

- **How real P2P IPFS works:** Normal URLs say *where* a file sits (`server.com/file`). IPFS says *what* the file is by hashing its chunks into a **CID**. Peers across the network find who holds a CID via a **Distributed Hash Table (DHT)** and swap verified chunks directly (**Bitswap**). Because IPFS is public, we **always encrypt before uploading**—even if 100 peers store a copy, none can read it.
- **What this Semester 1 code ([mvp/ipfs.py](mvp/ipfs.py)) does:**
  - By default, it computes the deterministic `bafybei...` CID and stores one local copy at `mvp/storage/ipfs/<cid>.enc`, so demos work reliably offline without running an IPFS daemon.
  - If you export `PINATA_JWT`, `upload_encrypted()` also pins the encrypted file to **Pinata's IPFS nodes**, putting it onto the real public IPFS network.

---

## 4. Two-Semester Roadmap

- **Semester 1 (Complete — `mvp/`):** Working FastAPI + SQLite + single-page Web Dashboard prototype with AES-256-GCM encryption, RSA-2048 key wrapping, expiry & revocation, IPFS CID storage, and a SHA-256 hash-chained audit log.
- **Semester 2 (Planned):** Upgrade 1-to-1 sharing to **Ciphertext-Policy Attribute-Based Encryption (CP-ABE)** (e.g., `Dept: CS AND Role: Student`), add cryptographic revocation and digital signatures, move access rules and audit logs onto **Ethereum Solidity smart contracts**, and run latency/gas benchmarks.

---

## 5. Quick Start (Run in 2 Steps)

### Step 1: Start the Web Server
Run from the project root (`/home/dakshdua/UOH/Project`):
```bash
.venv/bin/python -m uvicorn --app-dir mvp main:app --reload --port 8000
```
*(Already inside `mvp/`? Run `../.venv/bin/python -m uvicorn main:app --reload --port 8000`.)*

Open in your browser:
- **Web Dashboard:** `http://127.0.0.1:8000/`
- **Interactive API Docs (Swagger):** `http://127.0.0.1:8000/docs`

### Step 2: Run the Automated Tests (Optional)
Open a **second terminal** in `/home/dakshdua/UOH/Project` while the server runs:
```bash
# Offline crypto tests (no server needed)
.venv/bin/python mvp/test_slice2.py
.venv/bin/python mvp/test_slice3.py

# Live API end-to-end tests (requires server running)
python3 mvp/demo_runner.py
python3 mvp/test_slice4.py
python3 mvp/test_slice5.py

# Hands-on crypto learning scripts
./Study/Lab/run_all.sh
```

*(Tip: When switching back to earlier Git slice branches with `git checkout <branch>`, run `rm -f mvp/mvp.db` first so SQLite recreates that slice's table schema cleanly.)*

---

## 6. Project Structure & Git Branches

| Folder / Branch | Purpose |
| :--- | :--- |
| [`mvp/`](mvp/README.md) | Working Semester 1 FastAPI app, crypto engine, IPFS store, SQLite DB, and Web UI (`templates/index.html`) |
| [`Study/`](Study/00-Start-Here.md) & [`Study/Lab/`](Study/Lab/README.md) | Beginner crypto primer, paper breakdowns, roadmap, and 6 runnable Python learning demos |
| [`Downloads/`](Downloads/) & [`Papers/`](Papers/) | Research PDFs (Paper A & Paper B) and literature survey |
| **Git Branches** | `slice-1-baseline` → `slice-2-encryption` → `slice-3-key-wrapping` → `slice-4-expiry-revocation` → `slice-5-audit-log` → `slice-6-ipfs-ui` |

---

## 7. Verified Test Results & Captured Snapshots

All automated checks passed on `slice-6-ipfs-ui`:
- **`test_slice2.py` & `test_slice3.py`:** Confirmed AES-256-GCM encryption/tamper detection (`InvalidTag`) and RSA-OAEP envelope sharing.
- **`demo_runner.py` & `test_slice4.py`:** Confirmed unauthorized users receive `403`, authorized recipients decrypt `200 OK` byte-for-byte, expired links return `403`, and `POST /revoke` blocks access immediately.
- **`test_slice5.py` & `/audit/verify`:** Verified **35** continuous hash-chained audit entries (`status: "VALID"`, `latest_hash: 6515b122...`) across UI uploads and all test runs, with every ciphertext stored at `plaintext_size + 16` bytes (the GCM tag) under `mvp/storage/ipfs/<cid>.enc`.

<details>
<summary><strong>Click to expand exact captured API responses (/audit/verify, /users, /files, and all 35 /audit/logs blocks)</strong></summary>

### `/audit/verify` Summary
```json
{
  "status": "VALID",
  "total_entries": 35,
  "latest_hash": "6515b12211006d67b1f1675e31b85921e608b72cba2436926386527f645dd38a",
  "message": "Audit chain is 100% cryptographically intact."
}
```

### `/users` Sample Entry
```json
{
  "id": "841874de99d74c3cbe0e1f443c4a103b",
  "username": "Daksh",
  "role": "student",
  "public_key_pem": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAp+Afg2ltJZhcCP5kxX5N\nvU7bNrFf6bSV20opszjjkTPAdumJpBljHlZvcn+LDUOqMFLWMOaKEsXltRLsImRB\nZwcXmG2OhEklajwYtyJIuDIgO9JRVLeU8AuXHk/AZxHXBIjNCdjgu3I5BJPyzaxj\n9PGMKxArvTlHxwu8ORp5PkBcL9/OjpPaYs9cAB7W7f2gnp54Ix0gW0bnDs5CWHKY\nuBWV4123TgnVXOr3GG6uu9hxlDh7A08SrCsMSI6vmaGanF6v7HFA1tLCL1MY4rbO\nxQiGTxukJXMZkwZicTTjqq1tBJ7mk0FiAXmR9cY3e9Be+zE/oGHdPp3Nj2g60itZ\nzwIDAQAB\n-----END PUBLIC KEY-----\n",
  "created_at": "2026-12-02T18:16:37.599612+00:00"
}
```

### `/files` Snapshot (4 Encrypted Files)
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

### `/audit/logs` Complete Verified Chain (Entries 1–35)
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

</details>
