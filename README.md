# pandale arch repo

General pacman repository for my projects, served via GitHub Pages.

## Setup

The packages and databases are signed (`SigLevel = Required`). Import
the signing key once, verify its fingerprint, then locally sign it:

```bash
curl -fsSLO https://pandalec.github.io/arch-repo/pandale-repo.asc
gpg --show-keys pandale-repo.asc
sudo pacman-key --add pandale-repo.asc
sudo pacman-key --lsign-key 531878C3031F546E48DC3E60919E665E0ACD3D80
```

Verify the fingerprint shown by `gpg --show-keys` against a trusted
source (e.g. the README of the project you came from) before locally
signing the key:

`5318 78C3 031F 546E 48DC 3E60 919E 665E 0ACD 3D80`

`/etc/pacman.conf`:

```ini
[pandale]
Server = https://pandalec.github.io/arch-repo/$arch
SigLevel = Required
```

## Key rotation

If the key ever changes, the new `pandale-repo.asc` appears at the
repo root; re-run the import and locally sign the new fingerprint.

Packages are published by the release workflows of the source
projects.
