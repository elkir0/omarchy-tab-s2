# Omarchy on the Galaxy Tab S2 (SM-T715)

Public repository: the 64-bit Omarchy image, its installer, which stays on the tablet as the rescue,
the modem stack and the hardware findings. The loader in PARAM and the arm64 kernel patches are in
the fork [elkir0/bnuuyloader](https://github.com/elkir0/bnuuyloader).

The work is in `arm64/`, `boot/`, `modem/` and `docs/`. `image/` is the 32-bit release's image, no
longer developed; many of its scripts have a namesake in `arm64/rootfs/`, so check which one you
opened. It is not dead code: the arm64 build reads its package lists, and releases are packed with
`image/tools/pack-odin`.

## Commands

- Off-device tests, no Docker: `for t in arm64/tests/*/run.sh; do bash "$t" || echo "FAILED $t"; done`.
  `sleep` takes several minutes and prints only at its end; `usb-link` needs the git tags.
- `python3 -m unittest discover -s boot/tests`, and the same with `-s modem/shannond/tests`.
- Installer, rescue and initramfs: `bash boot/tests/test_initramfs.sh` (Docker, privileged container).
- Image: `bash arm64/rootfs/build.sh --target omarchy --ssh-pubkey FILE` (Docker, network, 20 GB,
  up to 45 minutes). One package: `arm64/rootfs/tools/build-pkg NAME`.
- A change in `modem/` reaches the image only once it is committed and staged again with
  `arm64/rootfs/tools/stage-t715-modem`: the build keeps an archive that is already there.
- The CPU is ARMv8.0: a prebuilt aarch64 binary may die there with SIGILL. Check a new one with
  `arm64/tools/t715-isa-audit`.
- `out/` and `arm64/rootfs/out/` are ignored by git but hold release kernels, among them the one the
  installer runs on (`out/mainline-v105`). Do not clean them.

## The tablet is real hardware, in daily use

`device/`, the `ondevice/` test directories and ssh to `172.16.42.1` act on it as root as soon as it
is plugged in. Use them only when the request is to act on the tablet; builds and the tests above
never reach it.

- Never write BOOTLOADER, EFS (the IMEI), m9kefs1-3, RADIO, CDMA-RADIO or BOTA. CACHE holds the 64-bit
  kernel's slots behind a small file system: do not resize or format it.
- PARAM is written only by the installer and the fork's loader tools, from that tablet's own copy.
  The installer refuses a PARAM it does not know: do not loosen that check. Line N of
  `boot/golden/loader.sha256` goes with line N of `boot/golden/stock.sha256`.
- BOOT and RECOVERY hold the rescue that puts a lost loader back. Write them only with
  `device/write-part.sh`, BOOT first, while the loader works, and RECOVERY once that rescue has run.
- `device/README.md` describes the 32-bit period: its table of what BOOT and RECOVERY hold is out of
  date, and the scripts that call `adb` need an Android the reference tablet no longer has.
- No clock or voltage outside the board's own tables: they are one chip's, and mainline's generic ones
  are too low for it. An undervolted CPU computes wrong without a message.
- The modem's boot programs eFuses: never cut it during its boot, and stop it before rebooting into a
  test kernel. Never dial an emergency number, even as a test.
- Do not `cat` the PMIC's regmap (it clears interrupts) or read the registers of a block that may be
  powered off (the bus hangs). Restart with `systemctl reboot`, never through the watchdog.

The full rules: `docs/hardware/CPUFREQ.md` section 8.4, `docs/hardware/MODEM.md` section 8.

## What is published

- Nothing that identifies or locates the owner, in a file or a commit message: identifiers, network
  names, places, habits, times of day (`docs/PRIVACY.md`). Kernel command lines and raw logs carry
  identifiers. No Samsung firmware, PARAM image or sensor mode table either.
- A new clone needs `git config core.hooksPath .githooks`. If a hook says "generic checks only", the
  private lists were not found: say so before going further. Do not bypass the hooks.
- `post-commit` rewrites the author and the date, so the hash `git commit` prints is not the final one.
  Rebase with `--committer-date-is-author-date`.
- A release image is built without `--ssh-pubkey`; the knob `t715.telnet=1` opens a root shell without
  a password and is for tests only. `boot/golden/release` must hold the version being released.
- The documents separate what was seen on the tablet from what was only built or tested on a computer.
  Keep that distinction. A change users see goes in `CHANGELOG.md`, and in `README.md`,
  `docs/INSTALL-ARM64.md` and `arm64/docs/ROADMAP.md` where they speak of it.
- `HANDOVER.md` and `PROGRESS.md`, cited under `docs/journal/`, are not published: they are not
  missing files.

## Where to read

| For | Read |
|---|---|
| the image: contents, build, boot mark, watchdog | `arm64/docs/ROOTFS.md` |
| the installer, the rescue, the boot knobs | `boot/README.md` |
| what is done and what is open | `arm64/docs/ROADMAP.md` |
| the split between the two repositories | `docs/ARM64.md` |
| one part of the hardware | `docs/hardware/` |
| the 32-bit kernel's patch series and their order | `kernel/README.md` |
