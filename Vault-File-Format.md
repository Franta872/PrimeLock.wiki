# 📦 Vault File Format

My goal is simple: a user should see **one vault file**, not a directory full of encrypted pieces.

The current plan is to make `.vault` files into ZIP archives, similar in principle to how a `.docx` document is a ZIP container holding several files.

## What's inside?

```text
MyFiles.vault
├── manifest.json
└── database.db
```

| Entry | What it contains | Encrypted? |
| --- | --- | --- |
| `manifest.json` | Format version, salt, Scrypt parameters, wrapped root key | **No**, but the root key stored there is encrypted |
| `database.db` | SQLite tables, folders, file metadata and encrypted file BLOBs | **Yes**, using SQLCipher |

> [!IMPORTANT]
> The ZIP format itself is **not** the security mechanism. SQLCipher protects the database, and Fernet protects the file contents and the wrapped root key.

## Why keep the manifest outside the database?

The app needs the salt and encrypted root key **before** it can derive the key used to open SQLCipher. If that information were only inside the encrypted database, it couldn't be read without already having the database key.

The manifest solves this circular dependency.

## Example manifest

The exact format hasn't been finalized, but it might look like this:

```json
{
  "format_version": 1,
  "kdf": {
    "name": "scrypt",
    "salt": "BASE64_SALT_HERE",
    "n": 16384,
    "r": 8,
    "p": 1
  },
  "wrapped_root_key": "FERNET_TOKEN_HERE"
}
```

The values above are **examples**, not final production settings. Salt and encrypted key bytes need to be encoded as text before they're stored in JSON.

> [!CAUTION]
> Because the manifest comes from an untrusted file, the app must validate its size, types, version and KDF parameters before using them. Otherwise even a malformed vault could cause crashes or excessive memory usage.

## Opening a vault

1. Read `manifest.json` from the archive.
2. Ask for the master password.
3. Use Scrypt to derive the wrapping key and decrypt the root key.
4. Derive the SQLCipher and Fernet keys using HKDF.
5. Extract the **still-encrypted** database to a private working location.
6. Open it with SQLCipher and let the user browse its contents.

SQLCipher needs a regular database file to work with. It can't treat an arbitrary ZIP entry as a normal writable SQLite file.

## Why not encrypt everything twice?

SQLCipher protects the database file as a whole. Fernet provides a separate application-level layer for the individual file contents. That extra layer is useful for learning and may provide some separation, but **two layers don't automatically mean twice the security**.

See also: [[Key Hierarchy]] · [[Saving and Recovery]]
