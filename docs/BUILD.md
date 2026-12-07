# How the recovery is produced, signed and verified

This is the plan until the maintainer's sources and OTA format are confirmed
(see [COLLAB.md](COLLAB.md)). It is intentionally honest about what CI can and
cannot do.

## What gets built

Target: a bootable **recovery image for begonia** (A-only, dedicated recovery
partition) that verifies and applies the official Axion OTA packages.

The image must come from the **same manifest, device tree and kernel** as the
ROM build it targets. That is the whole point: OTA signature verification and
the recovery ramdisk stay aligned with no manual patching.

## Why plain GitHub-hosted CI is not enough for the build itself

An AOSP recovery build needs a full source sync (tens of gigabytes) and long
compilation. GitHub-hosted runners have limited disk and a 6-hour job limit,
which makes a from-scratch full sync unreliable. Two workable options:

1. **Maintainer build + CI publishing (recommended for the first release).**
   Sai Krishna's build server produces `recovery.img`; CI in this repository
   verifies and publishes it:
   - compute SHA-256 for the image and the OTA package,
   - write `SHA256SUMS`,
   - attach artifacts to a GitHub Release,
   - update the download table on the site (via a small `versions.json`).
2. **Self-hosted runner with a persistent source cache.**
   A machine (or cloud VM) with the Axion manifest cached builds
   `recoveryimage` on `workflow_dispatch`, then uploads the same artifacts.
   This is the long-term path if we want fully reproducible public builds.

## Signing

- **Option A — Axion keys.** Release builds are signed with the maintainer's
  keys. Users can verify the signing certificate on the page. Preferred if the
  maintainer agrees.
- **Option B — test-keys.** Builds are signed with AOSP test keys and the page
  labels them **test-signed**. Such a recovery must not be presented as an
  official ROM image; it only needs to apply *already signed* OTA packages,
  which is a different trust chain.

Never distribute an unsigned image.

## Boot branding

The boot chain is part of the deliverable, not an afterthought:

1. **SIM splash** — rendered from `branding/splash.html` to
   `docs/assets/splash-sim.png` (1080×2340, avatar logo + "RECOVERY" caption).
   The recovery theme shows it first, straight from the ramdisk.
2. **Axion animation** — the ROM's own boot animation, chained after the
   splash. It stays the maintainer's asset; embedding it in the recovery theme
   needs his explicit OK (tracked in `COLLAB.md`).
3. **Recovery home** — the SIM Recovery menu (install/update, backup, wipe,
   mount, advanced, reboot), using the same logo and accent colours as the page.

Theme files land in `branding/` once the recovery flavour is fixed (AOSP
recovery uses a plain splash bitmap; a TWRP-style theme additionally needs
`ui.xml` and the splash image at the panel resolution).

## Release checklist

1. Image built from the pinned manifest revision; revision recorded.
2. Booted on a physical begonia: SIM splash → Axion animation → recovery UI,
   no flicker or stretched frame.
3. Recovery UI opens; ADB sideload works; internal-storage and OTG apply work.
4. Applied a full OTA package in recovery; first boot succeeds; build
   fingerprint matches the package.
5. Applied an incremental package where applicable.
6. `sha256sum` recorded for every artifact; `SHA256SUMS` committed/attached.
7. Site download cards enabled with the release link and checksums.
8. If test-signed: badge and warning visible on the page.
9. Rollback path tested (previous package still applies).

## Artifacts per release

| File | Notes |
|---|---|
| `sim-recovery-begonia-<build>.img` | Recovery image, flash to `recovery` |
| `SHA256SUMS` | Hashes for the image (and mirrored OTA, if any) |
| `BUILD-NOTES.md` | Manifest revision, signing key fingerprint, test results |

OTA packages stay with the maintainer unless mirroring is agreed; the site
links them and lists the matching SHA-256.
