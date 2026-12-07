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

## Release checklist

1. Image built from the pinned manifest revision; revision recorded.
2. Booted on a physical begonia: recovery UI opens, ADB sideload works,
   internal-storage and OTG apply work.
3. Applied a full OTA package in recovery; first boot succeeds; build
   fingerprint matches the package.
4. Applied an incremental package where applicable.
5. `sha256sum` recorded for every artifact; `SHA256SUMS` committed/attached.
6. Site download cards enabled with the release link and checksums.
7. If test-signed: badge and warning visible on the page.
8. Rollback path tested (previous package still applies).

## Artifacts per release

| File | Notes |
|---|---|
| `axion-recovery-begonia-<build>.img` | Recovery image, flash to `recovery` |
| `SHA256SUMS` | Hashes for the image (and mirrored OTA, if any) |
| `BUILD-NOTES.md` | Manifest revision, signing key fingerprint, test results |

OTA packages stay with the maintainer unless mirroring is agreed; the site
links them and lists the matching SHA-256.
