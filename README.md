<h1 align="center">Cryptomator IOS - Vault Encryption and Biometric Unlock on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Cryptomator IOS, vault encryption, biometric unlock, cloud storage security, AES encryption</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cryptomator IOS on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://warm-systems-1922.github.io/cryptomator-ios/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A mobile app developer who also handles client contracts and tax paperwork, using Cryptomator IOS on Windows to keep the encrypted vaults synced through cloud storage. Five years in, mostly unlocking vaults by biometrics before editing, checking or shipping sensitive files.

## Opening question

> Q: What does a typical day look like with Cryptomator IOS?

The user unlocks the encrypted vault with Touch ID or passcode in the iOS app, edits a document there, and the change lands in the synced cloud folder. On Windows the same vault opens in a mounted drive letter, so desktop tools read the files directly with AES decryption happening on the fly.

## On the workflow

> Q: How do you start a new project or vault?

The user adds a new vault in the Cryptomator IOS app, picks the cloud folder it should live in, and sets a passcode. From then on, the vault appears in the app list and in File Explorer on Windows, and the biometric unlock prompt is ready before any file is touched.

> Q: What happens in the middle of a working session?

Mid-session the user keeps one vault mounted on Windows through the Cryptomator drive and a second open in the iOS app for quick edits. File name encryption stays on, so even the PDFs and spreadsheets syncing through the cloud provider are unreadable to anything outside the vault.

> Q: How do you wrap up and deliver files?

The user re-locks the vault in the iOS app, confirms the sync icon has settled, then exports nothing: the encrypted files are the delivery. On Windows the mounted drive is simply locked, and the share link the client receives points at ciphertext that only passcode or biometric unlock can open.
​
## Hot takes

| Topic | Hot take |
|---|---|
| Biometric unlock | worth enabling day one |
| Passcode length | longer than feels convenient |
| Filename encryption | best kept at defaults |
| Cloud sync | pick one provider per vault |
| Vault splitting | overrated for small teams |

## Closing question

> Q: What would you tell someone starting with Cryptomator IOS today?
​
Turn on biometric unlock the same day you create the first vault, and keep the passcode in a password manager as a fallback. Touch ID makes the daily unlock fast enough that people stop leaving vaults open, which is the whole point of encrypting in the first place.

## Notes

Cryptomator is an open source project; Cryptomator IOS refers to the iOS app listed under its trademark. Windows 10/11 access runs the desktop companion to the same vault format. Features and menus may differ between app versions.

<!-- m:bd79852c53 -->
