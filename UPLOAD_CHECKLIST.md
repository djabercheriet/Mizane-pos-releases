# Upload checklist — MIZANE POS release repository

## Before uploading these files

- [ ] Confirm the public release that should be offered first (the working plan says v1.0.2).
- [ ] Confirm the release's `.exe` installer and release notes are attached to the correct GitHub Release.
- [ ] Publish the intended release; a draft is not publicly downloadable and is not available to the public updater.
- [ ] Confirm the latest-release URL opens the published release and shows the installer under **Assets**.
- [ ] Confirm the installed app's updater points to `djabercheriet/Mizane-pos-releases` and that an older installed version can detect the published release.
- [ ] Add genuine screenshots from the actual released build.
- [ ] Calculate and publish a SHA-256 checksum only for the exact installer asset that customers download.
- [ ] Verify email, WhatsApp and portfolio links.
- [ ] Keep installer binaries in GitHub Releases rather than committing them to the repository.
- [ ] Do not add private source code, tokens, credentials, databases or customer backups.

## Suggested GitHub repository About section

**Description:** `Official MIZANE POS Windows releases, update channel, and customer documentation.`

**Website:** `https://github.com/djabercheriet/Mizane-pos-releases/releases/latest`

**Suggested topics:** `point-of-sale`, `pos-system`, `retail-management`, `windows`, `inventory-management`, `desktop-application`, `arabic`, `electron`
