# AGENTS.md — Danube Cloud / ESDC-CE platform

This repository is the **ESDC-CE platform project**: the Danube Cloud Community Edition
management console plus the recipes used to build the SmartOS platform it runs on.
It is separate from the local dashboard (`/zpooldata/home/paolo/Analisi_Smartos`), which
has its own rules and is never pushed here.

## Repository

| Item | Value |
|---|---|
| Fork (push target) | `https://github.com/marcheschi/esdc-ce.git` |
| Upstream | `https://github.com/erigones/esdc-ce.git` |
| Working branch | `erigonos-2026` (platform build work) |
| Other branches | `erigonos-2026-upstream`, `master` (kept close to upstream) |
| Sister checkout | `../esdc-py3` (Python 3 port work, same fork) |
| Build factory | `../esdc-factory` (USB image / Ansible, separate clone) |

- Do not push to upstream `erigones` and do not force-push shared branches.
- Commit messages in English, area prefix: `platform:`, `gui:`, `api:`, `docs:`.
- Keep `master` clean for upstream merges; put local platform work on `erigonos-2026`.

## What lives in `platform/erigonos-2026`

Material to rebuild the ErigonOS 2026 platform (`esdc_20261126T091550Z`, later
`esdc_20261129T220819Z` with the runtime fix), rebased on SmartOS `release-20260903`.

| File | Role |
|---|---|
| `README.md` | build procedure, patch contents, USB upgrade and rollback |
| `smartos-live-erigonos-2026.patch` | build/adaptation delta for the `smartos-live` tree (7 files) |
| `build-fix.sh` | idempotent source fixes, run before every build (toolchain differences) |
| `etcrelease-fix.py` | `tools/build_etcrelease` tolerates a git tree without remote/commit |
| `nsadmin-fix.py` | `cmd/nsadmin/Makefile` tolerates a missing `BUILDVERSION_EXEC` |
| `illumos-18349.patch` | runtime fix for illumos #18349 (`pchsmbus` panic on X4150/sun2) |

Only `illumos-18349.patch` changes runtime behaviour; everything else is build
adaptation. Keep it that way: a platform build must stay an `esdc_<stamp>` release, not a
vanilla SmartOS.

## Build

Prerequisites: a SmartOS 2026 build VM with pkgsrc (`build-essential`, `nasm`,
`cdrtools`, `smartos-build-tools`, `libxslt`, `gsed`, `pigz`, `gawk`, `python312`) and
pkgsrc `git` in `/opt/local/bin/git`. The bundle `dist/` must contain
`illumos-adjunct.20240926.tgz` and the closed bins (`on-closed-bins*.i386.tar.bz2`).

```sh
tar xzf erigonos-2026-src.tar.gz && cd erigonos-2026
cd smartos-live
patch -p1 < /path/to/esdc-ce/platform/erigonos-2026/smartos-live-erigonos-2026.patch
cd ..
sh platform/erigonos-2026/build-fix.sh
FORCE_PKGSRC=1 SKIP_PKGIN=yes MAX_JOBS=12 ./setup.sh
# result: smartos-live/output/platform-<stamp>.tgz
```

- `build-fix.sh` and the two Python helpers use build-host paths under
  `/data/erigonos-2026`: adapt them if the tree is elsewhere.
- `illumos-18349.patch` is read from `/data/illumos-18349.patch` (or `PATCH_FILE=…`);
  `build-fix.sh` applies it to both trees and removes the `pchsmbus` objects.
- A full build takes about 39 minutes with `MAX_JOBS=12` (16 vCPU / 32 GB).
- `default.configure-build` points to local `file://` closed bins and `illumos-adjunct`:
  that is environment setup, not part of the patch, and `setup.sh` rewrites it.

## Verify before publishing a platform

1. `setup.sh` completes and `output/platform-<stamp>.tgz` exists.
2. `platform/etc/version/platform` inside the tgz matches the stamp.
3. `boot_archive` and kernel hashes match the shipped `.hash`/`sha1` files.
4. On a node: `usb-platform-upgrade.sh -u file:///var/tmp/platform-<stamp>.tgz -s file:///var/tmp/md5sums.txt`
   verifies md5, copies to the pcfs partition, swaps `platform/`, then `start /SYS`.
5. Rollback is the same script with `-f -u file:///zones/PAOLO/platform-<release>.tgz`.
6. Boot sequence must reach `SmartOS Version esdc_<release> 64-bit` and the wscons login;
   check `zpool status -x`, `svcs -x` and `zoneadm list -cv` afterwards.

## Rules

- No closed binaries, build artefacts, `.tgz`/`.img.gz` or customer data in commits.
- No passwords, BMC/IPMI credentials or customer IP addresses in the repository, in
  commits or in chat. The platform recipes contain none.
- `graphify-out/` is local analysis output: keep it untracked, do not commit it.
- GUI/API changes follow upstream Django conventions; run the existing tests under
  `api/tests` when touching them (`./manage.py test` inside the management zone).
- Do not deploy to production nodes without an explicit request. The dashboard project
  reads the fleet; this repository only produces the platform.
