# 🔐 PrimeLock Wiki

Welcome to the **PrimeLock** Wiki! This is where I document how my encrypted file manager is supposed to work, why I chose certain technologies, and what I've learned while making it.

> [!IMPORTANT]
> **PrimeLock is still in development.** The pages here describe my current plans, not a finished or security-audited application. Please don't trust an experimental version with your only copy of important files.

## What is PrimeLock?

PrimeLock is my **CS50x Final Project**, written in Python. The idea is to create a desktop application that feels a bit like a file explorer, except the files are stored inside an encrypted vault.

A vault should be **one portable `.vault` file**. Inside it, I plan to keep an encrypted SQLite database and the information needed to unlock it.

I originally tried building PrimeLock as an **Apple Shortcut**. That turned out to be rather painful for anything more complicated than a simple automation, so I decided to start again with Python.

## Where to start

| Page | What's inside |
| --- | --- |
| [[Key Hierarchy]] | The diagram showing how a password unlocks the database and files |
| [[Vault File Format]] | Why I'm using ZIP, JSON and SQLCipher together |
| [[Saving and Recovery]] | What **Save** should do and how I plan to avoid losing data |
| [[Security Notes]] | What PrimeLock should protect and what it probably can't |
| [[Design Decisions]] | A record of the important choices, including their downsides |

## Planned technologies

| Technology | Job |
| --- | --- |
| **Python** | Application logic |
| **CustomTkinter** | Desktop interface |
| **SQLite + SQLCipher** | Encrypted database |
| **Fernet** (`cryptography`) | Encrypting individual file contents and wrapping the root key |
| **Scrypt** | Deriving a wrapping key from the master password |
| **HKDF** | Deriving separate keys for the database and files |
| **ZIP + JSON** | Keeping the vault in a single portable file |

> [!NOTE]
> The [main repository](https://github.com/Franta872/PrimeLock) will contain the actual program and its README. This Wiki is for explanations and diagrams. I'll update it as the implementation develops.

---

**Current stage:** learning the GUI, designing the database and preparing to build the first version.
