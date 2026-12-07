<div align="center">
  <img src="docs/assets/avatar.jpg" width="120" alt="SIM Recovery logo">
  <h1>SIM Recovery — begonia</h1>
  <p><strong>Recovery &amp; OTA page for Axion on the Redmi Note 8 Pro (<code>begonia</code>).</strong><br>
  Branded SIM. Built in cooperation with the Axion maintainer, Sai Krishna.</p>
  <p><a href="https://sim2090.github.io/axion-begonia-recovery/"><strong>▶ Live site: sim2090.github.io/axion-begonia-recovery</strong></a></p>
</div>

---

## What this project is

A recovery image — **SIM Recovery** — built for **Axion 2.9 (Android 16, begonia)** whose job is to keep
the update path alive when the phone can't update or boot by itself:

- boots with the SIM splash, then the maintainer's Axion animation, then the recovery home,
- applies the maintainer's **official OTA packages offline** (internal storage,
  USB-OTG or ADB sideload),
- keeps the recovery, the ROM and the OTA signatures from the **same device tree
  and kernel** so packages verify by construction,
- publishes every artifact with **SHA-256 checksums**, and
- documents a **data-preserving rescue procedure** for bad system-level mods.

The public page lives in [`docs/`](docs/): install steps, update flow,
downloads, rescue guide and FAQ. GitHub Pages serves it from the `docs/`
folder on `main`, so every push publishes immediately — no build step, no
workflow file.

> **Status: early access.** The site is live. The first recovery build is
> pending the maintainer's sources and the OTA package format — see
> [`docs/COLLAB.md`](docs/COLLAB.md) for the exact checklist. Download cards on
> the site stay disabled until the first verified release exists; nothing is
> advertised as downloadable before it can be hashed and tested.

## Repository layout

| Path | Contents |
|---|---|
| `docs/` | The public page (static HTML/CSS/JS) served by GitHub Pages |
| `branding/` | Splash source (`splash.html` → `docs/assets/splash-sim.png`) and future theme assets |
| `docs/COLLAB.md` | Cooperation checklist with the Axion maintainer (sources, OTA format, hosting, signing, branding) |
| `docs/BUILD.md` | How the recovery will be produced, signed and verified |
| `LICENSE` | MIT |

## Roadmap

- [x] Public project page and repository
- [x] Cooperation checklist with the maintainer
- [x] SIM branding: avatar logo, splash and boot flow
- [ ] Receive device tree / kernel / OTA format
- [ ] Produce and test the first recovery image
- [ ] Publish first release with `SHA256SUMS`
- [ ] Mirror official OTA packages (or link + checksum when > 2 GB)
- [ ] Link the page from the maintainer's channels

## Related

- [axion-begonia-fixes](https://github.com/SIM2090/axion-begonia-fixes) —
  SHAREit privileged-app fix and the Axion PC Mode rotation bug report
  ([docs/ROM-ISSUE.md](https://github.com/SIM2090/axion-begonia-fixes/blob/main/docs/ROM-ISSUE.md)).

## Safety

Flashing a recovery does not wipe data; only Factory reset does. An OTA update
replaces `/system`, so system-level mods must be re-applied afterwards. Never
flash a file whose SHA-256 does not match the published value.

## Credits

- **Sai Krishna** — Axion ROM maintainer (sources, official OTA packages).
- **SIM2090** — recovery tooling, page, checksums and CI.

Axion ROM is the maintainer's work; this repository is not affiliated with Xiaomi.

## License

MIT — see [LICENSE](LICENSE).
