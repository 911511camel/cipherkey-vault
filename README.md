# CipherKey Vault

A single-file, client-side zero-knowledge API key manager built with HTML, Tailwind CSS, and the Web Crypto API.

## Features

- **Client-Side Encryption**: Derives a 256-bit `AES-GCM` key from your master password using `PBKDF2` (100,000 iterations, `SHA-256`, 16-byte random salt) and encrypts secrets with a random 12-byte IV via the browser's `SubtleCrypto` API.
- **Local Storage Persistence**: Stores only the encrypted ciphertext payload (`salt`, `iv`, `data`) in `localStorage` (`cipherkey_vault_store_v1`).
- **Auto-Lock Security**: Automatically locks the vault and clears in-memory decrypted keys after 10 minutes of inactivity, or manually via **Lock Vault**.
- **Key Organization**: Add, edit, delete, mask/unmask, and copy credentials with support for provider/service names, aliases, environments (`Production`, `Staging`, `Development`), tags, and notes.
- **Search & Views**: Real-time search across names, providers, tags, and notes, environment filtering, and Grid / Compact Table view modes.
- **Encrypted Backup & Restore**: Export and import encrypted JSON vault backups, or purge local vault data.

## Usage

Open `index.html` directly in a modern web browser or host it on GitHub Pages.

> **Note:** All cryptographic operations and storage happen locally in your browser. Back up your encrypted vault JSON file and master password safely—lost master passwords cannot be recovered.
