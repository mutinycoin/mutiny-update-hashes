# mutiny-update-hashes

Confirmed SHA-256 hashes of the current Mutiny releases (main network), in `hashes.json`.

- Each platform entry gives its version, the update file, its SHA-256 and size. `download` is the full first-install download (Windows, which includes the genesis file). For Mutiny OS, `sha256` is the hash of `mutiny-release.txt` (pass it to `mutiny-update apply --sha256`), and `archive` is the archive that note pins.
- `urls` lists public download locations, in order: this repository (`releases/`, `os/main/`) and the copy on update.mutinycoin.io. A client downloads from any of them and installs only if the SHA-256 matches.
- `os/main/` is the folder Mutiny OS's updater reads (`mutiny-release.txt` and the archive it pins).
- Mutiny releases have no signing key. They are pinned by hash and built reproducibly (same commit + toolchain = same bytes). The same `hashes.json` is published on https://update.mutinycoin.io/hashes.json (uploaded by hand, never synced from GitHub; from app 0.5.1; the 0.5.0 app and phone 0.3.10 read https://mutinycoin.io/updates/hashes.json), and the two copies must match byte for byte.
