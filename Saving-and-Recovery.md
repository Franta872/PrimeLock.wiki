# 💾 Saving and Recovery

Encrypting some bytes is easy compared with making sure a user doesn't lose their files when the app crashes.

> [!NOTE]
> **This page is a plan**, not a claim that these safeguards have already been implemented or tested.

## Working copy vs saved vault

While a vault is open, PrimeLock should keep the **SQLCipher-encrypted database** in a private temporary working directory. The `.vault` archive represents the last successful save.

```mermaid
---
config:
  look: handDrawn
  theme: dark
  fontFamily: '''Source Code Pro Variable'', monospace'
  themeVariables:
    fontFamily: '''Source Code Pro Variable'', monospace'
---
flowchart TB
    A["Open .vault"] --> B["Read manifest and unlock keys"]
    B --> C["Encrypted working database"]
    C --> D["User makes changes"]
    D --> E{"Save?"}
    E -- No --> D
    E -- Yes --> F["Commit and obtain a consistent database snapshot"]
    F --> G["Build a new ZIP archive"]
    G --> H["Validate new archive"]
    H --> I["Atomically replace the previous .vault"]
    I --> J{"Exit?"}
    J -- No --> D
    J -- Yes --> K["Close database and clean up"]
```

## When the user clicks Save

1. Finish outstanding database transactions and pause writes.
2. Obtain a **consistent** encrypted database snapshot. Don't copy a live SQLite database without accounting for its journal or WAL files.
3. Build a new ZIP archive alongside the original.
4. Include the current manifest and encrypted database snapshot.
5. Check that the archive contains the expected files, and verify the database can actually be opened with the correct key.
6. Flush the new archive and replace the old one using a same-filesystem atomic replace where supported.
7. Only clean up temporary resources once the save has succeeded.

A rename alone doesn't guarantee every byte has reached stable storage. I'll need to test the actual save procedure and its failure modes.

## What if the app crashes?

| Situation | Intended result |
| --- | --- |
| Crash while editing | The last saved `.vault` should still work |
| Crash while building replacement ZIP | The old archive should remain available |
| Crash after a successful save | The latest committed vault should reopen |
| Wrong password | No files should be exported or overwritten |

> [!WARNING]
> Temporary files are a sensitive part of the design. Hidden filenames or UUIDs do **not** provide security. The working directory needs restrictive permissions, and SQLCipher may create auxiliary database files.

## Backups

Atomic saves are **not backups**. A perfectly saved mistake is still a mistake.

I plan to support a backup option that creates another valid, encrypted `.vault` file. It should be tested by actually restoring the copy, not just checking that a ZIP was created.

## Password changes

A password change should only change the wrapped root key, salt and related parameters in the manifest. The root key and the database/file keys should remain the same.

The updated manifest should be published through the same careful save process as other vault changes. A broken manifest could make the entire vault impossible to unlock.

See also: [[Vault File Format]] · [[Security Notes]]
