# 🧠 Design Decisions

I want to remember *why* I made decisions, not just what I ended up coding. Some of these choices might change once I start implementing PrimeLock.

| Decision | Why I chose it | Trade-off | Status |
| --- | --- | --- | --- |
| **Python** | I know it well and can focus on the application | Desktop packaging needs care | Planned |
| **CustomTkinter** | More modern-looking UI than standard Tkinter | Still need to learn layout and event handling | Learning |
| **One `.vault` ZIP archive** | Easy to move, back up and understand | Rebuilding an archive on save is more complicated | Proposed |
| **SQLCipher** | Protects the entire SQLite database at rest | Requires another driver and careful handling of working files | Tested separately |
| **Fernet for file BLOBs** | I want authenticated encryption at the application layer | Uses memory proportional to file size; another key to manage | Prototyped |
| **Scrypt for passwords** | Password-based key derivation with a tunable cost | Needs sensible, stored parameters | Prototyped |
| **Random root key, wrapped by password** | Allows password changes without re-encrypting files | Wrapped key and metadata must be saved reliably | Prototyped |
| **HKDF subkeys** | Separates file and database keys by purpose | `info` labels must remain stable | Designed |
| **Explicit Save** | Familiar file-explorer/document workflow | Unsaved changes can be lost on crash | Proposed |

## Things I haven't decided yet

- Exact database tables for folders and files
- Limits for large files and memory use
- Whether recovery keys are worth implementing
- Backup/version-history behavior
- Handling two open copies of the same vault
- Packaging and installation on different operating systems

> [!TIP]
> A project plan is allowed to change. The important part is knowing when a choice becomes a real feature and testing it before claiming it works.

See also: [[Vault File Format]] · [[Security Notes]]
