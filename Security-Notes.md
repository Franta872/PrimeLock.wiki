# 🛡️ Security Notes

PrimeLock is a **learning project**, but I still want to understand what the cryptography does and, just as importantly, what it *doesn't* do.

> [!WARNING]
> **Not audited. Not production-ready.** I won't use experimental versions as the only copy of important files, and nobody else should either.

## What I want to protect

The main goal is to protect the **contents of a closed vault** if someone obtains a copy of its `.vault` file but doesn't know the password or the encryption keys.

The design also aims to hide filenames, folder structure and database metadata by using SQLCipher. Individual file contents will have an additional Fernet layer.

## What the design does not magically solve

| Problem | Why it's still a problem |
| --- | --- |
| Weak master password | An attacker with the vault can attempt offline password guesses |
| Malware on an unlocked computer | It may be able to read plaintext or steal keys from the running app |
| Forgotten password | Without a recovery mechanism, the vault may be permanently inaccessible |
| Deleted or corrupted vault | Encryption doesn't replace backups |
| Stolen old backup | A new password doesn't make the old copy disappear |
| Corrupt or malicious ZIP/JSON | The app must validate sizes, paths, structure and parameters |
| Crashes during save | Data preservation depends on a careful write process |

## Key handling rules

- Generate the vault root key with a cryptographically secure random generator.
- Never store plaintext passwords, wrapping keys or root keys in the archive.
- Store the random salt and KDF settings so the wrapping key can be reproduced.
- Use different HKDF `info` values for database encryption and file encryption.
- Use established libraries, not homemade AES or a homemade cipher.
- Never print passwords or keys into logs.
- Avoid unnecessarily keeping decrypted file contents on disk.

## Why Fernet and SQLCipher?

**Fernet** authenticates encrypted file data, meaning unauthorized changes can be detected during decryption.

**SQLCipher** encrypts SQLite database pages at rest. It lets the application run ordinary SQL after the correct key has been supplied.

Both have limits. Fernet processes the complete message in memory, so large-file support will need separate design work. An unlocked SQLCipher connection returns plaintext values to Python. The extra Fernet layer may reduce exposure in some situations but does not protect against complete control of the unlocked app.

## Password changes vs key rotation

Changing the **password** rewraps the same root key. Changing the **root key** means deriving new encryption keys and migrating affected ciphertext. These are different operations.

See also: [[Key Hierarchy]] · [[Saving and Recovery]]
