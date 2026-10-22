# Session summary: shared-install "Access is denied" and version management

Written for: ads-deploy maintainers and whoever administers the shared install on this VM.

## Problem

`ads-deploy` was installed to `C:\ProgramData\ads-deploy` by an admin account (`yanns`). Another account (`claude-agent`) running `pytmc` got:

```
ImportError: DLL load failed while importing etree: Access is denied.
```

## Diagnosis

- The folders were fine: `BUILTIN\Users` had read+execute on them.
- Individual files in the pytmc env (`lxml\etree.cp314-win_amd64.pyd`, `jinja2\*.py`, `epics_pypdb` metadata, ...) carried an explicit, non-inherited ACL with no `BUILTIN\Users` entry. The affected account could not even read their ACL (`icacls`/`Get-Acl` returned "Access is denied").
- The leading suspect was pixi/uv hardlinking files from the installing admin's cache. The `PIXI_NO_HARD_LINKS=true` and `UV_LINK_MODE=copy` settings already in `bootstrap.cmd` do not fix the ACLs by themselves. Hardlinks were never confirmed, because `fsutil hardlink list` was denied.

## What did not work

- `icacls <dir> /grant "*S-1-5-32-545:(OI)(CI)RX" /T /C`, run from a non-elevated and then an elevated shell. It only adds an allow entry on top of the bad ACL. About 5,500 files stayed unreadable, with the same list each time.

## What worked

```
takeown /F C:\ProgramData\ads-deploy\toolenvs /R /D Y
icacls  C:\ProgramData\ads-deploy\toolenvs /reset /T /C
```

`/reset` replaces each file's ACL with the one inherited from its parent folder. After it, `pytmc` ran from `claude-agent`.

## Known harmless leftover

About 121 files stayed unreadable after the reset. All the ones seen were pytmc's own test fixtures under `site-packages\pytmc\tests\projects\...`. They have very long paths with spaces and parentheses, which `icacls` cannot open. Nothing uses them at runtime. `icacls` has no exclude option, so a recursive reset always reports a few failures. A non-zero `icacls /C` exit must therefore not be treated as fatal.

## Code changes (on `mnt_new_design`)

- `bootstrap.cmd` exists only on this branch, not on `master`.
- Already on the branch before this session: `UV_LINK_MODE=copy`, `PIXI_NO_HARD_LINKS=true`, and an `icacls /grant` step.
- Pulled in during this session:
  - `a7b6bc7`: suppress `icacls` per-file errors on the MAX_PATH-exceeding test fixtures.
  - `bc387a2`: reset ACLs with `takeown` plus `icacls /reset` on shared installs, skipping pytmc's `tests` tree.
- A bundle of an earlier local version of the `bc387a2` change is at `C:\Users\claude-agent\ads-deploy-acl-fix.bundle`.

## Verification

- A clean `bootstrap.cmd` run as `yanns`, then:
  - `epics-dev` (standard user) compiled a PLC project IOC.
  - `claude-agent` runs `pytmc` and imports `lxml`.
- Test accounts on the VM: `epics-admin` (administrator) and `epics-dev` (standard user).
- Not verified: the standalone `ads-deploy install` path (outside `bootstrap.cmd`) on a fresh install, and the per-tool reset's directory walk beyond a path-selection check.

## Removing `yanns` (not done yet)

Nothing in the shared install references `C:\Users\yanns`: no config, shim, PATH or environment variable mentions it. `WinDevAgent\yanns:(I)(F)` entries in ACLs become harmless orphaned SIDs once the account is gone, since `SYSTEM` and `Administrators` keep full control. From an elevated shell as `epics-admin`:

```
net localgroup Administrators
net user yanns /delete
rmdir /S /Q C:\Users\yanns
```

If the profile delete is denied, run `takeown /F C:\Users\yanns /R /D Y` first.

## Designed but not implemented

An uninstall and version-management design was approved but not built. The plan is in `C:\Users\claude-agent\.claude\plans\there-s-one-thing-we-woolly-diffie.md`.

- **Default/latest:** `toolenv.latest_installed_version` scans installed versions each call, so removing the latest re-points the default to the next-highest with no extra code.
- **`ads-deploy uninstall TOOL/VERSION`:** new subcommand that deletes one tool version's env. It uses `takeown`, a grant for Administrators and the `\\?\` long-path prefix. It warns if a pin file still names the removed version.
- **`bootstrap.cmd --uninstall [--yes]`:** a full wipe of the shared dir or the per-user install, with a guard that the target looks like an ads-deploy install. This is drafted but was discarded with the local reset. A patch copy is in the session scratchpad: `...\scratchpad\bootstrap-uninstall.patch`.
- **Reproducible stacks:**
  - `stack.toml` pins `ads-deploy`, `pytmc` and `make` per project, with `pathmunge.toml` as a fallback.
  - Published named stacks live in `ads_deploy/stacks/<name>.toml`.
  - The `ads-deploy` on PATH becomes a launcher that re-runs the pinned ads-deploy version from `toolenvs/ads-deploy/<version>`.
  - With no `stack.toml`, it warns once and uses the latest installed versions.
  - One-off overrides: `--use TOOL/VER` and `--stack NAME`.

## Open points

- Git URL and tag naming for installing ads-deploy versions (assumed `v*` tags from hatch-vcs).
- Format and contents of the first published stack.
- Whether the launcher should warn when the pinned ads-deploy is older than its own version.
