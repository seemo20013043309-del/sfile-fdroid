# Sfile — F-Droid repository

This is a self-hosted F-Droid repository distributing [Sfile](https://github.com/seemo20013043309-del/sfile),
an Android file manager with FTP / SFTP / SMB / WebDAV support.

## Adding the repo to the F-Droid client

F-Droid client → Settings → Repositories → `+`:

- URL:
  `https://seemo20013043309-del.github.io/sfile-fdroid/fdroid/repo`
- Fingerprint (SHA-256):
  `1F 4C 5A 05 FE FF 8E C3 F0 C8 A1 81 EE A3 62 49 A8 93 18 94 E1 BA A7 E4 0E 1B D3 FF 45 60 C5 EC`

Or on the phone, open this page with the F-Droid app installed and tap the
link below — the client offers to add the repo:

[Add repo with fingerprint](https://seemo20013043309-del.github.io/sfile-fdroid/fdroid/repo?fingerprint=1F4C5A05FEFF8EC3F0C8A181EEA36249A8931894E1BAA7E40E1BD3FF4560C5EC)

## Layout

- `fdroid/repo/` — the repository itself: signed index (`index.jar`, `index-v1.json`,
  `index-v2.json`), the APKs and icons. The index fingerprint above is the key
  the F-Droid client uses to verify it.
- The fdroidserver config and index-signing keystore live outside this repo on purpose.

The repo is rebuilt with `fdroid update` after every release.
