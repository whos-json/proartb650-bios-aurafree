# ProArt B650-CREATOR BIOS 4104 — Aura LED update disabled

Modified ASUS ProArt B650-CREATOR BIOS **4104** that stops the endless
"BIOS is updating LED firmware" loop.

| File | Contents |
|---|---|
| `ProArt-B650-CREATOR-4104-AuraSkip.CAP` | Aura LED firmware update disabled |
| `ProArt-B650-CREATOR-4104-AuraSkip-ProArtLogo.CAP` | Same, plus a ProArt boot logo |

Both files are stock 4104 except for the changes listed below.

## Problem fixed

The BIOS kept trying to update the Aura LED controller firmware on every boot.
Each time it showed "updating LED firmware", tried to flash the chip and forced a reboot, so the board got stuck in a loop.

## Changes (both files)

7 bytes changed in the Aura update driver (`E98D33CD-1AEB-46B1-A4B6-0BB4CC655C26`):

| Offset | Original | New | Effect |
|---|---|---|---|
| `0x112B` | `74 0F` | `90 90` | The update never runs: no message, no flash attempt, no forced reboot |
| `0x930` | `48 89 5C 24 20` | `31 C0 C3 90 90` | The BIOS reports the Aura chip as "not found", so nothing in the BIOS talks to it |

Structural changes needed to fit the patched driver back in:

- Recompressed the section containing the driver, using ASUS's exact LZMA settings.
- Updated the section and file size fields, and recalculated the file's header checksum.
- Added one standard 608-byte padding entry at `0x16527B0`. The recompressed section came out 613 bytes smaller, and the padding fills that gap so nothing after it moves.

## Logo file only

- The boot logo is now the ProArt logo on black, 672 × 378, 24-bit BMP (same format as stock).
- The logo file was recompressed with ASUS's settings and grew from 6 KB to 26 KB, using free space directly after it. Nothing else moved.

## Not changed

- Size: 33,558,528 bytes, same as stock.
- Capsule header and signature block are identical to stock, but the signature no longer matches the contents.
- AMD firmware, microcode, settings and NVRAM, and every other module are identical to stock. The bundled Aura firmware (`AULA3-AR32-0309`) is still there, just unused.

## Flashing

**EZ Flash will reject these files** because the signature no longer matches.
Use **USB BIOS Flashback** instead: rename the file as the manual says, copy it to a FAT32 USB drive and use the Flashback port and button.

## Trade-offs

- Onboard lighting and the ARGB headers will probably not work.
- The BIOS Aura settings won't do anything.
- **To undo:** flash any stock ASUS BIOS.

Use at your own risk.
