# mutiny-update-hashes

Confirmed SHA-256 hashes of the current Mutiny releases (main network), in `hashes.json`.

- Each platform entry gives its version, the update file, its SHA-256 and size. `download` is the full first-install download (Windows, which includes the genesis file). For Mutiny OS, `sha256` is the hash of `mutiny-release.txt` (pass it to `mutiny-update apply --sha256`), and `archive` is the archive that note pins.
- `urls` lists public download locations. It is empty while the update files are not yet hosted publicly.
- Mutiny releases have no signing key. They are pinned by hash and built reproducibly (same commit + toolchain = same bytes). The same `hashes.json` is published on https://mutinycoin.io/updates/hashes.json, and the two copies must match byte for byte.
