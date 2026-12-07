# Collaboration checklist — Axion maintainer (Sai Krishna)

Everything below is what we need to turn the public page from a scaffold into
real, verified downloads. Each item has the reason it matters. Decisions are
tracked at the bottom; move them to **Accepted** as they are confirmed.

## 1. Sources

- [ ] Exact manifest branch used for `2.9-NOESIS-20261130-OFFICIAL-PICO-begonia`
      (Axion manifest URL + revision).
- [ ] Device tree repository + branch (`device/xiaomi/begonia` or equivalent).
- [ ] Kernel repository + branch.
- [ ] Whether the vendor blobs / prebuilts are fetchable by CI or must be
      supplied privately.
- [ ] Confirmation that the tree is buildable outside your build server
      (a public CI needs deterministic, downloadable sources).

Why: the recovery must be built from the same tree as the ROM, otherwise OTA
signature verification and the recovery ramdisk can drift apart.

## 2. Recovery model

- [ ] Confirm the partition layout: begonia is A-only with a dedicated
      `recovery` partition — correct? Any extra config (dm-verity, AVB) that a
      custom recovery must preserve?
- [ ] Decide: **AOSP recovery built from the Axion tree** (recommended — OTA
      compatibility by construction) or a TWRP-style build (needs a maintained
      TWRP branch for Android 16).
- [ ] Confirm which build target produces the image (`recoveryimage` from the
      full tree vs. a prebuilt you publish yourself).
- [ ] Does the official OTA flow expect the **stock recovery** only, or will it
      accept any recovery as long as the package verifies?

## 3. OTA package format

- [ ] Full package, incremental, or both? Filename convention?
- [ ] Signature scheme: AOSP signature verification (which keys — test-keys or
      release keys?), or a plain zip with a published checksum?
- [ ] Metadata the package expects (build fingerprint, timestamp, device name).
- [ ] If the in-ROM Updater reads a JSON/manifest, share its schema and where
      it is hosted — we can mirror it or point at yours.

Why: "update the OS from recovery" only works if the recovery verifies and
applies exactly the packages your Updater ships.

## 4. Signing and trust

- [ ] Who signs recovery builds? Can release builds be signed with Axion keys,
      or do we publish **test-signed** builds, clearly labeled on the page?
- [ ] Where should users verify the signing certificate (stated on the page)?

## 5. Hosting

- [ ] Where do OTA packages live today? Permission to mirror them on GitHub
      Releases with a SHA-256 list?
- [ ] Package size: GitHub caps a single release asset at **2 GB**. If a
      package is larger, we link to your host and publish the checksum only —
      confirm that is acceptable.
- [ ] Retention: keep older packages available for rollback?

## 6. Public presence

- [ ] Official links to list on the page (website, Telegram, GitHub, XDA…).
- [ ] Attribution you prefer (name/alias, link to your profile).
- [ ] May the page link to your downloads and be linked back from your
      channels?
- [ ] Permission to link the project as "SIM Recovery" alongside the Axion name.

## 7. Branding and boot

- [ ] Brand name: the recovery is called **SIM Recovery** (name "SIM", avatar
      logo). OK to reference "for Axion" on the page and in the recovery?
- [ ] Boot chain: SIM splash → **Axion boot animation** → recovery home.
      May we embed the Axion animation frames in the recovery theme, or should
      the animation stay on normal boots only?
- [ ] Theme accents: the page uses dark surfaces with teal/green accents
      (palette in `docs/styles.css`); any Axion brand colours we must respect?

## 8. Testing

- [ ] Test device or a way for you to smoke-test builds (boot recovery, apply
      an OTA, rollback).
- [ ] Criteria for labeling a build "stable" vs "test".

## Our commitments

- Every artifact is published with SHA-256 and a build provenance note.
- No unofficial mirrors; anything not from you is labeled as such.
- Test-signed builds are never presented as official.
- Immediate takedown or correction on your request.
- The page stays in English; the tool/report side can stay bilingual.

## Decisions

| # | Decision | Status |
|---|---|---|
| 1 | Recovery built from Axion tree (AOSP) rather than TWRP | Open |
| 2 | First release test-signed vs Axion-signed | Open |
| 3 | Mirror OTA on GitHub vs link to maintainer host | Open |
| 4 | Page linked from official channels | Open |
| 5 | Brand "SIM Recovery" + SIM splash before the Axion animation | Open |
