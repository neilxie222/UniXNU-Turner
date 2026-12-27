# UniXNU-Turner

UniXNU device repository for the **REDMI K Pad** (`turner`, MediaTek Dimensity
9400+ / MT6991; China 25079RPDCC, global 25079RPDCG).

This is a new port seeded from
[UniXNU-Dali](https://github.com/localhosts-A/UniXNU-Dali) (REDMI K80 Ultra,
same MT6991 SoC): the Dali-specific names were rewritten to the turner
identities. **Host builds 2026-12-27: source-only XNU builds for turner and the
one-core DarwinBoot -> source XNU QEMU handoff passes** (GitHub Actions run
52046367748); the DEBUG UEFI firmware and UEFI-only menu payload also compile
in CI (UEFI-Turner run 52050632799). **The hardware has not been booted; the
user's bootloader is locked.** Every "verified on a real device" result in
inherited notes (for example `docs/unattended-cycle.md`, `TURNER.md` in the
firmware repo) is Dali evidence and does not describe turner.

Read [docs/turner-bringup.md](docs/turner-bringup.md) for the hardware facts
already extracted from the turner stock vendor_boot FDT and for the inputs that
still have to come from the physical tablet.

## Sources and baselines

| Piece | Baseline |
| --- | --- |
| Generic UniXNU | `neilxie222/UniXNU` @ `83dadfe498e6b2259b9d03b0e979756b50e45808` — a fork of `localhosts-A/UniXNU` @ `eeb1a1f24cd0f2133b45eb831cfbac1e0091edc7` whose only change is repinning the `drivers/NativeMetal` gitlink (`100be55dc19f8387753a0dee00e3eee9fc9fedf5`) after upstream rewrote that submodule's history; early-boot builds do not use the GPU driver |
| Firmware | `localhosts-A/UEFI-Dali` @ `7fd1759281f285050c860ac996f385a8150a3cf1`, renamed to `UEFI-Turner` |
| Device repo | `localhosts-A/UniXNU-Dali`, renamed to this repository |
| Target OS profile | iPadOS 17.7.11 (21H461), iPad Pro 12.9-inch 2nd generation (`iPad7,1`) |

Keep the three trees as siblings:

```text
UEFI-Turner/      Mu-Silicium firmware port (MT6991 platform, turner board package)
UniXNU-Turner/    This device repository
UniXNU/           Generic UniXNU checkout at the pinned commit
```

Private device inputs (live FDT, backup, logs, built images, seeds) stay
outside all repositories.

## Current milestone

Same starting point as Dali: a single-core XNU early-boot checkpoint through
UniXNU and DarwinBoot. Storage, root and iOS userland are later milestones.
See [docs/turner-bringup.md](docs/turner-bringup.md) for status and blockers.

## Known turner identities

| Item | Value | Source |
| --- | --- | --- |
| Device / SoC | REDMI K Pad / MT6991 (Dimensity 9400+; `ro.hardware=mt8799`) | stock vendor_boot DTB, TWRP device tree |
| Display | 1880 x 3008, 165 Hz | TWRP `BoardConfig.mk` |
| Touch | Novatek NT36536E | TWRP `README.en.md` |
| Battery | 7500 mAh, 67 W | TWRP `README.en.md` |
| Boot image | vendor_boot header v4, page 4096; kernel 0x80000000, ramdisk 0xA6F00000, DTB 0x87C80000; partition 64 MiB | TWRP `BoardConfig.mk` |
| Boot method | no separate recovery partition; `fastboot boot` is not usable on turner, flash `vendor_boot` / the active boot slot instead | TWRP `README.en.md` |
| RAM size | 12 GiB physical (user-confirmed; the +4 GB is HyperOS memory extension, not DRAM) | user, 2026-12-27 |

## Build (host side)

The Dali flow is kept unchanged. The kernel needs macOS + Xcode; the firmware
needs the Mu EDK2 toolchain on Linux. See the Dali baseline `README.md` history
and the firmware `TURNER.md` for the full commands. The top-level shape:

```sh
# macOS: source XNU (same pinned UniXNU commit as Dali)
# Linux: firmware
MU_PYTHON=/path/to/mu-venv/bin/python bash ../UEFI-Turner/build-turner.sh \
  /absolute/path/to/verified-turner-backup ../UniXNU ../UniXNU-Turner
```

`scripts/make-turner-adt.py` is the Apple DT generator. It validates the live
turner FDT (not the stock vendor_boot copy); pass `--fdt` or set
`TURNER_RUNTIME_FDT` and `--dram-size`.

## Licence

BSD-2-Clause-Patent (inherited from UniXNU-Dali).
