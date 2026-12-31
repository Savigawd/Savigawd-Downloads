# Security

This document describes how Vaulltaren protects your data, what it does
**not** protect against, and how to report a vulnerability.

> **Audit status:** Vaulltaren has not been audited by an independent third
> party. The design below was reviewed internally (see
> [Security review](#security-review)). All cryptographic primitives come from
> the [RustCrypto](https://github.com/RustCrypto) project; the app implements no
> ciphers, MACs or KDFs of its own.

## Reporting a vulnerability

Please report security issues privately by email to contact@savigawd.com or
through the contact options on [savigawd.com](https://savigawd.com). Do not
post them publicly. Include the version, steps to
reproduce and the impact you expect. We aim to acknowledge reports within a few
days.

## Cryptographic design

### Keys

```
master password ──Argon2id(salt, m, t, p)──► KEK₁ ─┐
recovery key (240 bits + 16-bit checksum) ─HKDF──► KEK₂ ─┼─ XChaCha20-Poly1305 wrap ─► vault key (random 256-bit)
Windows Hello signature over random challenge ─HKDF──► KEK₃ ─┘                              │
                                                                                           ▼
                                                        XChaCha20-Poly1305(vault JSON, AAD = file header)
```

- **Vault key:** 256 random bits from the OS CSPRNG (`getrandom`), generated once per vault.
  Changing the master password re-wraps this key; item data is not re-encrypted.
- **Key slots:** each slot stores the vault key wrapped with its own key-encryption key
  (KEK), a fresh 192-bit nonce, and AAD `sgvault/keyslot/v1/{vault_id}/{kind}`, which
  binds a slot to its vault and type.
- **Argon2id presets:** Balanced 64 MiB / 3 passes / 4 lanes, Strong 256 MiB / 4 passes,
  Maximum 1 GiB / 4 passes. A file header asking for parameters outside 19 MiB–2 GiB,
  2–64 passes or more than 16 lanes is rejected, so a tampered file cannot downgrade
  the KDF or exhaust memory.
- **Recovery key:** 240 random bits plus a 16-bit SHA-256 checksum, shown as 13
  base32 groups. The checksum catches typos before any decryption is attempted.
- **Windows Hello:** Windows creates an RSA key pair protected by Windows Hello (and
  the TPM where available) through `KeyCredentialManager`. To unlock, Windows signs a
  random 32-byte challenge stored in the vault header. PKCS#1 v1.5 signatures are
  deterministic, so the signature serves as a secret that is only available after
  the user passes Windows Hello on this PC and account. HKDF-SHA256 derives the
  slot key from it. Enrollment checks that two signatures match before the slot is
  created. KeePassXC uses the same construction.

### File format (`.sgvault`)

```
"SGVAULT\x01" | u16 version | u32 header length | header JSON | nonce (24 B) | ciphertext + tag
```

- The **header** holds only the vault id, creation time, a revision counter, KDF
  parameters and the key slots (wrapped keys, salts, Hello challenge). The whole
  header is the AAD of the body, so changing any header byte makes decryption fail.
- The **body** is the entire vault — titles, usernames, URLs, notes, folders, tags,
  icons, timestamps, password history — serialized as JSON, length-prefixed and
  padded to a 4 KiB multiple to hide its exact size, then encrypted with
  XChaCha20-Poly1305 under a fresh random nonce on every save.
- **Attachments** are separate files in `<vault>.attachments/`, each encrypted with
  its own random key, which is stored inside the encrypted body. Their AAD binds each
  file to its vault and attachment id, so files cannot be swapped between vaults or
  items.
- **Saves are atomic:** write to a temporary file, flush to disk, then rename. The
  previous version is kept as `<vault>.sgvault.bak`.
- **Rollback warning:** the app records the highest revision it has opened for each
  vault and warns if a file with a lower revision is opened later.

### Exports

- `.sgvexport` files use the same container with a single password slot, derived
  from the export password with Argon2id, and include attachments.
- Plain CSV / JSON exports are unencrypted by design. They require the master
  password and a warning confirmation.

## What stays on disk unencrypted

| Location | Contents |
| --- | --- |
| `%APPDATA%\Vaulltaren\config.json` (or `Data\` in portable mode) | Preferences; for each known vault: its **label**, **file path**, last-opened time, highest revision seen and color |
| Vault file header | Vault id, creation time, revision, KDF parameters, wrapped keys |
| WebView2 profile (`%LOCALAPPDATA%\com.savigawd.vaulltaren`) | Browser cache for the UI and generator preferences in `localStorage`. No vault data. |

The vault label is unencrypted so the lock screen can show it. Do not use a
sensitive name for a vault.

## Threat model

### Protected against

- **Theft of the vault file, backups or exports** (lost laptop, stolen backup drive,
  cloud-synced folder leak). Contents are confidential and tamper-evident; the
  attacker can only make offline guesses, each slowed by Argon2id.
- **Tampering with the file**, including slot swapping, header edits, KDF downgrade,
  truncation, or substituting attachments from another vault. All are detected by
  AEAD authentication.
- **Shoulder surfing and screen capture:** secrets are masked until revealed, and
  the window is excluded from screenshots and screen sharing by default.
- **Clipboard leakage:** copied secrets are cleared after a timeout (30 s by
  default), and only if the clipboard still holds what the app copied. They are
  marked for exclusion from clipboard history and cloud clipboard sync.
- **Walk-up access to an unlocked PC:** auto-lock on inactivity, Windows lock and
  sleep. Lock on minimize and lock on close are optional.
- **Online guessing through the UI:** unlock attempts are throttled with exponential
  backoff starting at the third failure.
- **Network observers:** the app is offline by default. Opt-in features use TLS
  (rustls) and send no vault data. Breach checks use k-anonymity with response
  padding.
- **Malicious import files:** importers parse untrusted data defensively and reject
  oversized input; attachment ids are validated against path traversal; website
  icons are size-limited, and SVG icons are refused.

### Not protected against

- **Malware running as your Windows user while the vault is unlocked.** It can read
  process memory, capture keystrokes, read the clipboard, or drive the UI. No
  password manager can defend against a compromised account.
- **Keyloggers capturing the master password**, or a compromised Windows Hello setup.
- **A weak master password.** Argon2id slows guessing but cannot make a short or
  common password safe. The app requires at least 8 characters and a minimum zxcvbn
  score, and recommends a random passphrase.
- **Losing both the master password and the recovery key.** There is no back door
  and no server-side reset; the data is unrecoverable.
- **Anyone who can pass Windows Hello on your account**, e.g. someone who knows your
  Windows PIN. Windows Hello unlock is only as strong as your Windows sign-in. It is
  optional and can be removed at any time.
- **Rollback by an attacker who also controls `config.json`.** The rollback warning
  depends on the revision recorded there.
- **Physical attacks on a running, unlocked machine** (cold boot, DMA).

## Memory handling

- The Rust backend keeps keys in `Zeroizing` buffers and zeroizes the decrypted vault
  when it locks. Passwords received over IPC are wrapped in `Zeroizing<String>`.
- Copying a secret (`copy_field`) happens entirely in the backend, so the secret
  never passes through JavaScript.
- **Limitation:** to display or edit an item, its decrypted fields are sent to the
  WebView. JavaScript strings cannot be wiped, so they remain in WebView memory until
  garbage collected. The item list only carries non-secret summaries, and the UI
  clears its state on lock.
- Windows may write process memory to the page file or a hibernation file. Use
  BitLocker (full-disk encryption) to protect those files.

## Application hardening

- **Tauri capabilities** limit the WebView to window controls and the open/save file
  dialogs. There is no filesystem, shell or HTTP access from JavaScript; everything
  goes through validated Rust commands.
- **Strict Content Security Policy:** no remote scripts, no `eval`, and images only
  from `self` and `data:` URLs. Tauri's `freezePrototype` is enabled.
- `open_url` only opens `http`/`https` links, through the OS default browser.
- No secrets appear in logs. Release builds have no console, and the panic handler
  prints only a generic message, without payloads.
- **Pasted and dropped pictures** reach the backend as bytes. They are accepted only
  when their file signature is PNG, JPEG, GIF or WebP, and they are encrypted like any
  other attachment. Decrypted previews live in memory only and are dropped on lock.
- **Service logos** are bundled SVG paths rendered from the app's own code; they are
  never fetched, so recognizing a service sends nothing anywhere.
- **File paths from the UI:** imports, attachments and exports receive file paths
  from the UI, which gets them from the native open/save dialogs. A compromised
  WebView could therefore ask the backend to read or write a file the user can
  access. The strict CSP, the absence of remote content and the frozen prototypes
  make such a compromise unlikely; moving file pickers into the backend is on the
  roadmap.
- Single-instance enforcement, so a second launch focuses the running app instead
  of opening a second session on the same file.

## Security review

An internal review covered:

- **Crypto use:** nonces are always random 192-bit (XChaCha), never reused; AAD binds
  slots, bodies and attachments to context; KDF parameters are bounded; key
  comparisons are constant-time.
- **Format parsing:** length fields are checked before allocation; the header JSON
  is size-limited; versions are checked; errors never echo input.
- **IPC boundary:** every command checks the vault is unlocked, validates ids, paths
  and enums, and returns typed errors without internal details. Permanent deletion
  requires the item to be in the trash first. Exports require the master password.
- **Breach check:** results are applied only if the password hash is unchanged
  since the check started.
- **Settings:** values are sanitized and range-clamped on the backend; hotkey
  registration rolls back on failure.

Dependencies: `npm audit` reports 0 known vulnerabilities (at release time).
Run `cargo audit` before each release.

Known follow-ups are listed in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#roadmap).
