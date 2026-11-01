# 🔑 Key Hierarchy

This is how I plan to unlock a PrimeLock vault. It looks complicated at first, but every algorithm has a different job.

> [!NOTE]
> **Planned design.** This diagram explains **opening and reading** a vault, not creating or saving one. It's not a diagram of the exact byte-level cryptographic formats.

## Unlocking a vault

```mermaid
---
config:
  theme: dark
  look: handDrawn
  layout: elk
  flowchart:
    curve: basis
    nodeSpacing: 45
    rankSpacing: 65
  themeVariables:
    fontFamily: monospace
    primaryTextColor: '#e2e8f0'
    lineColor: '#94a3b8'
---
flowchart TB
    vault["**Vault** ZIP"] --> manifest["manifest.json"] & database[("Encrypted SQLCipher database")]
    manifest --> salt["salt"] & params["Scrypt parameters"] & wrapped["Wrapped root key"]
    params --> n["n"] & r["r"] & p["p"]

    user["user"] -->|types| password["password"]
    password --> scrypt(["**Scrypt** KDF"])
    salt --> scrypt
    n --> scrypt
    r --> scrypt
    p --> scrypt
    scrypt e1@-->|derives| wrapping["Wrapping key"]

    wrapping --> unwrap(["**Fernet.decrypt**"])
    wrapped --> unwrap
    unwrap e2@-->|decrypts| root["Vault root key"]

    root --> hkdf_db(["**HKDF** - database"])
    root --> hkdf_file(["**HKDF** - files"])
    info_db["info: database"] --> hkdf_db
    info_file["info: files"] --> hkdf_file
    hkdf_db --> dbkey["**Database key**"]
    hkdf_file --> filekey["**File encryption key**"]

    dbkey -->|opens| database
    database e3@-->|SQL query| blobs["Encrypted file BLOBs"]
    blobs --> filedecrypt(["**Fernet.decrypt**"])
    filekey -->|Base64-encoded for Fernet| filedecrypt
    filedecrypt e4@-->|decrypts| plaintext["Decrypted file bytes"]

    vault@{ shape: loop-limit }
    user@{ shape: loop-limit }
    password@{ shape: hex }
    wrapping@{ shape: hex }
    root@{ shape: hex }
    dbkey@{ shape: hex }
    filekey@{ shape: hex }
    plaintext@{ shape: disk }

    style vault font-size:24px
    style user font-size:24px
    style password font-size:24px
    style info_file font-size:12px
    style info_db font-size:12px

    e1@{ animation: slow }
    e2@{ animation: slow }
    e3@{ animation: slow }
    e4@{ animation: slow }
```

### Legend

The legend is a **separate diagram** so it won't affect the main graph's layout.

```mermaid
flowchart LR
    outer["Outside input"]
    public["Public data"]
    secret["Secret key / data"]
    algorithm(["Algorithm / operation"])
    database[("Database")]
    output["Decrypted output"]

    outer@{ shape: loop-limit }
    secret@{ shape: hex }
    output@{ shape: disk }
```

> [!TIP]
> GitHub might display the hand-drawn style or animations differently from the latest Mermaid editor. The labels and arrows should still make sense without the effects.

## What each part does

| Part | Purpose |
| --- | --- |
| **Salt** | Random public input used with the password |
| **Scrypt** | Makes deriving a key from the password deliberately expensive |
| **Wrapping key** | Unlocks the encrypted (wrapped) root key |
| **Root key** | Random secret created when the vault is first made |
| **HKDF** | Derives different keys for different purposes from that root key |
| **SQLCipher key** | Opens the encrypted SQLite database |
| **Fernet file key** | Decrypts the encrypted BLOBs returned by SQLite |

### Why two HKDF boxes?

The root key is the same, but I use **two different `info` labels**. This represents two separate HKDF derivations. Mixing up those labels later would generate the wrong keys, so they need to stay consistent.

## Changing the master password

One of the best parts of this design is that **the root key doesn't have to change** when the password changes. The app can derive a new wrapping key and re-encrypt the *same* root key. The SQLCipher and file keys stay the same, so the files don't need to be re-encrypted just because the password changed.

This is different from **rotating the root key**, which requires a more involved migration.

> [!WARNING]
> Changing the password doesn't revoke a stolen copy of the root key or an older vault backup that an attacker can still unlock.

See also: [[Vault File Format]] · [[Security Notes]]
