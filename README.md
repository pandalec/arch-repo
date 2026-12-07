# pandale arch repo

General pacman repository for my projects, served via GitHub Pages:

```ini
[pandale]
Server = https://pandalec.github.io/arch-repo/$arch
SigLevel = Required
```

Import the signing key first (`pandale-repo.asc` at the repo root, see the
install instructions in the respective project's README).

Packages are published by the release workflows of the source projects.
