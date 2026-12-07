<img src="assets/the-mod-desk-logo.png" width="88" alt="The Mod Desk logo">

# The Mod Desk

Free Windows x64 modding workspace, owned by Gerald Fox (therollinfox), New York, USA.

**[Download The Mod Desk v0.11.2 installer](https://github.com/therollinfox/the-mod-desk-releases/releases/download/v0.11.2/The-Mod-Desk-Setup-v0.11.2-x64.exe)**

[Release notes](https://github.com/therollinfox/the-mod-desk-releases/releases/tag/v0.11.2) · [User guide](https://github.com/therollinfox/the-mod-desk-releases/releases/download/v0.11.2/FarmForge-User-Guide.html) · [Licence, privacy and third-party notices](https://github.com/therollinfox/the-mod-desk-releases/releases/download/v0.11.2/The-Mod-Desk-Legal-v0.11.2.zip) · [Library source materials](https://github.com/therollinfox/the-mod-desk-releases/releases/download/v0.11.2/The-Mod-Desk-Library-Sources-v0.11.2.zip)

Repair Mod and Repair ZIP scan saved files first, work on a separate complete copy, process supported repair modules and validate retained changes. This release fixes false texture-batch rollback: a damaged DDS header no longer hides unrelated unused-image findings during the initial dependency scan. The DDS error remains visible, quarantine still requires complete collection and validated image payloads, and genuine new errors or lost references still roll back. A separate-copy real-mod replay retained one 84-file texture batch with zero individual fallbacks in about 3.5 minutes. Manual review remains optional. Installed GIANTS tools can provide optional independent verification; they are not bundled.

The final installer passed 1,436 bundled-runtime tests, isolated installation/startup/uninstall, extraction and embedded-icon checks. This remains a development build: full editor parity, every diagnostic repair, all legacy geometry formats and gameplay/physics certification are incomplete. Preserve original mods and test repaired candidates in-game. The installer is not Microsoft Authenticode signed.

The Mod Desk is free to use under its included proprietary licence. Unauthorised redistribution, rehosting and sale of the proprietary application are prohibited. Share this official download page instead. Third-party licence rights remain intact, including the included library source/replacement offer.

The proprietary application source remains private. GitHub's automatically generated source archives for this download repository contain public download documentation and branding, not the application source. The library source-materials asset contains upstream third-party materials, not The Mod Desk's proprietary source.

The in-app update feed is [studio.json](https://github.com/therollinfox/the-mod-desk-releases/releases/latest/download/studio.json). Metadata uses the existing application update-signing key; the updater checks the installer size and SHA-256. The installed v0.11.1 client was verified to detect v0.11.2 through its normal automatic startup check; current v0.11.2 builds are not offered the same update again. Earlier download repository addresses redirect here.

Support, permissions and library-source requests: therollinfox@gmail.com

Independent software; not affiliated with or endorsed by GIANTS Software. Other marks belong to their respective owners.
