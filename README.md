ads-deploy
==========

ads-deploy creates and builds ADS-based EPICS IOCs from TwinCAT PLC projects
on the PLC programming node. It runs from the Visual Studio "External Tools"
menu and drives [PyTMC](https://github.com/slaclab/pytmc) and
[ads-ioc](https://github.com/pcdshub/ads-ioc). A single shared install can
serve every user account on the node.

ads-deploy is packaged with [uv](https://docs.astral.sh/uv/). The tools it
manages (pytmc, make) are provisioned with [pixi](https://pixi.sh/), which
installs both PyPI and conda-forge packages; uv alone only reaches PyPI,
which has no `make`. Docker and conda are not required. See
[DESIGN.md](DESIGN.md) for the design rationale.

Features
========

* Lint and verify pytmc pragmas
* Build ADS-based EPICS IOCs directly from Windows
* Generate IOC boot directories and Makefiles from a TwinCAT solution
* Generate Sphinx-compatible documentation from pytmc pragmas
* Install pinned, isolated versions of registered tools (pytmc from PyPI,
  make from conda-forge) and put them on `PATH` without activating an
  environment (`ads-deploy install` / `ads-deploy pathmunge`)
* Fetch or update the `ads-ioc` common IOC module (`ads-deploy fetch-ads-ioc`)
* Generate Visual Studio External Tools settings for the install location
  (`ads-deploy vssettings`)

Installation
============

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/),
   [pixi](https://pixi.sh/latest/installation/), and
   [Git for Windows](https://git-scm.com/download/win). Git for Windows also
   provides the `sh.exe` that GNU Make uses to run Makefile recipes.
2. Clone this repository (e.g. to `C:\Repos\ads-deploy`).
3. Run `bootstrap.cmd` from the repo root. Set `PYTMC_VERSION` and
   `MAKE_VERSION` to pin exact versions (recommended for real deployments,
   see [Strict, reproducible installs](#strict-reproducible-installs)), or
   leave them unset to install the latest releases:
   - Command Prompt (`cmd.exe`), pinned:
     `set PYTMC_VERSION=v2.22.2 && set MAKE_VERSION=4.4.1 && bootstrap.cmd`
   - Command Prompt (`cmd.exe`), latest:
     `bootstrap.cmd`
   - PowerShell, pinned:
     `$env:PYTMC_VERSION = "v2.22.2"; $env:MAKE_VERSION = "4.4.1"; .\bootstrap.cmd`
   - PowerShell, latest:
     `.\bootstrap.cmd`

   `bootstrap.cmd`:
   - installs `ads-deploy` and `pre-commit` as uv tools, usable without
     activation;
   - installs pytmc (PyPI) and make (conda-forge), each in its own pixi
     environment;
   - fetches the `ads-ioc` common module;
   - generates `external-tools.vssettings` for this install location.
4. In Visual Studio, go to **Tools > Import and Export Settings... > Import**
   and select the generated `external-tools.vssettings`. This adds the
   External Tools menu entries for any open TwinCAT solution.

Visual Studio External Tools settings are per-user, so each user does step 4
regardless of how ads-deploy was installed. The generated file contains the
resolved path to `ads-deploy`, because Visual Studio does not search `PATH`
for the command. For a per-user install, run `ads-deploy vssettings` on each
machine rather than copying the file. For a shared install, the one generated
file is what every user on that node imports.

### Installing for all users on the PLC programming node

By default, `bootstrap.cmd` installs into the current user's profile, where
other accounts can't see it. For a shared install, run `bootstrap.cmd` as
Administrator with `ADS_DEPLOY_SHARED_DIR` set to exactly this path:
```
set ADS_DEPLOY_SHARED_DIR=C:\ProgramData\ads-deploy
```
Use this exact path. Its default ACLs give regular users read and execute but
not write, so nobody can modify the shared install by accident, and
`ads_deploy/toolenv.py` auto-detects the shared pytmc and make environments
only at this location.

In shared mode, the install is made readable by every account:
- `bootstrap.cmd` first checks that the target directory is writable and
  stops with instructions if it isn't.
- uv and pixi install real copies (`UV_LINK_MODE=copy`,
  `PIXI_NO_HARD_LINKS=true`) instead of hardlinks into the administrator's
  own package cache, which other users can't read.
- After installing, `takeown` and `icacls /reset` make every file inherit
  the shared directory's permissions. `bootstrap.cmd` resets `uv-tools`,
  `uv-python` and `bin`; `ads-deploy install` resets each tool environment
  under `toolenvs` as it creates it, skipping pytmc's bundled test fixtures
  (their paths are too long for icacls). icacls failures are reported, not
  fatal. If a user still gets "Access is denied", reset manually as
  Administrator:
  ```
  takeown /F C:\ProgramData\ads-deploy\toolenvs /R /D Y
  icacls  C:\ProgramData\ads-deploy\toolenvs /reset /T /C
  ```

Other users only import the generated `external-tools.vssettings` (step 4).
Importing copies the settings into Visual Studio's per-user store, so the same
file can be handed to everyone (repo, network share, email). They don't run
`bootstrap.cmd` or `ads-deploy vssettings`, and they need no environment
variable or admin step: `toolenv_root()` checks `C:\ProgramData\ads-deploy`
for the shared tool environments before falling back to the per-user
`%LOCALAPPDATA%` default. With a different `ADS_DEPLOY_SHARED_DIR`, each user
must set `ADS_DEPLOY_TOOLENV_ROOT` to point at it.

Adding the tools to the system `PATH` is optional. It's only needed to run
`ads-deploy`, `pytmc`, `make` or `pre-commit` from a plain terminal; the
External Tools workflow uses absolute paths. `bootstrap.cmd` prints the
PowerShell command for an administrator to review and run instead of calling
`setx /M PATH`, which truncates values over 1024 characters and can corrupt
the machine `PATH`.

To try another tool version without affecting the shared install, run a
per-user `bootstrap.cmd` (with `ADS_DEPLOY_SHARED_DIR` unset) and your own
`ads-deploy vssettings`.

### Letting any admin maintain the shared install

`bootstrap.cmd` needs `uv`, `pixi` and `git` on `PATH`. The uv and pixi
installers default to the installing user's profile
(`%USERPROFILE%\.local\bin`, `%USERPROFILE%\.pixi\bin`), so a second
administrator won't have them. If several administrators maintain the
install, put uv and pixi in a shared location once:
- Command Prompt (`cmd.exe`):
  ```
  set UV_INSTALL_DIR=C:\ProgramData\uv\bin
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

  set PIXI_HOME=C:\ProgramData\pixi
  powershell -ExecutionPolicy ByPass -c "irm -useb https://pixi.sh/install.ps1 | iex"
  ```
- PowerShell, run directly. Don't wrap these lines in `powershell -c "..."`
  from an open PowerShell prompt: the outer shell expands `$env:...` first
  and the installer receives an empty value.
  ```powershell
  $env:UV_INSTALL_DIR = 'C:\ProgramData\uv\bin'
  irm https://astral.sh/uv/install.ps1 | iex

  $env:PIXI_HOME = 'C:\ProgramData\pixi'
  irm -useb https://pixi.sh/install.ps1 | iex
  ```

Then, as Administrator:
```powershell
[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','Machine') + ';C:\ProgramData\uv\bin;C:\ProgramData\pixi\bin', 'Machine')
```
Git for Windows' installer already has an "all users" option.

VS "External Tools" workflow
=============================

Each menu entry runs `ads-deploy` by its resolved path with a subcommand and
the full solution path as one argument. No wrapper script or bash is
involved. The two macros are joined without a space because `$(SolutionDir)`
ends in a backslash, and a quoted argument ending in `\"` escapes its own
closing quote and merges with the next argument. A path ending in `.sln`
avoids that.

| Menu entry | Command |
| --- | --- |
| Lint pragmas | `ads-deploy lint $(SolutionDir)$(SolutionFileName)` |
| Configure and build IOC(s) | `ads-deploy build $(SolutionDir)$(SolutionFileName)` |
| Record debugging | `ads-deploy debug $(SolutionDir)$(SolutionFileName)` |
| Project summary | `ads-deploy summary $(SolutionDir)$(SolutionFileName)` |
| Qt Designer | `designer` (not pytmc-specific, called directly) |

From a terminal, pass the full `.sln` path as one argument, e.g.
`ads-deploy build "C:\...\cc_test\cc_test.sln"`.

Managing tool versions
=======================

Installing a tool and exposing it on `PATH` are separate steps, as with
`ctrlenv-pathmunge` on Linux:

* `ads-deploy install <tool>/<version>` creates an isolated
  [pixi](https://pixi.sh/) environment for a pinned version of a registered
  tool, once. Reinstalling is a no-op unless ads-deploy would now generate a
  different `pixi.toml` (e.g. a changed dependency pin), in which case it
  rebuilds without `--force`. With no arguments, it installs every entry in
  the `[tool-versions]` table of the nearest `pathmunge.toml` (searched upward
  from the current directory). With no version (`ads-deploy install pytmc`),
  it installs the latest upstream release; pin versions for real deployments.
  Tools with a canonical version prefix in the registry use it for the install
  directory even when omitted from the command (for example,
  `pytmc/2.22.1` installs as `pytmc/v2.22.1`). Path resolution also falls back
  to existing unprefixed installs. Conda tools such as make keep their
  upstream version format.
* `ads-deploy pathmunge <tool>/<version> [<tool2>/<version2> ...]` prints one
  `PATH` fragment with the executable directories of already-installed tool
  versions. It fails, pointing you to `install`, if a version isn't
  installed. `ads-deploy build`/`lint`/`debug`/`summary` use the same
  resolution in-process (`vstools.tool_env`).

Each tool's package source is one entry in
[`ads_deploy/tool_registry.py`](ads_deploy/tool_registry.py). Adding a tool,
including a conda-forge-only one, means adding an entry, not install logic:

```python
REGISTRY = {
    "pytmc": ToolSource(ecosystem="pypi", package="pytmc"),
    "make": ToolSource(ecosystem="conda", package="make"),
}
```

```
$ ads-deploy install pytmc/v2.22.2
$ ads-deploy install make/4.4.1
$ ads-deploy pathmunge pytmc/v2.22.2 make/4.4.1
C:\...\toolenvs\pytmc\v2.22.2\.pixi\envs\default\Scripts;C:\...\toolenvs\make\4.4.1\.pixi\envs\default\Library\bin

$ ads-deploy versions pytmc
v2.22.2
```

`ads-deploy pathmunge <tool>` with no version uses the `pathmunge.toml` pin,
then the highest locally installed version, and fails only if none is
installed. This lookup is local and offline, unlike `ads-deploy install
<tool>`, which fetches the latest upstream release.

A project pins its versions with a `pathmunge.toml` next to its `.sln`:

```toml
[tool-versions]
pytmc = "v2.22.2"
make = "4.4.1"
```

```
$ ads-deploy install
INFO:ads_deploy.install:Installing every tool pinned in .\pathmunge.toml
```

### Strict, reproducible installs

By default, `ads-deploy install <tool>/<version>` pins only the top-level
package (e.g. `pytmc = "==2.22.1"`). Transitive dependencies resolve fresh on
every install, so two machines can end up with different versions. To lock
them, commit a `pixi.lock` once per tool/version:
```
$ uv run python -m ads_deploy install pytmc/v2.22.1 --save-lock
$ git add ads_deploy/lockfiles && git commit -m "Add pixi.lock for pytmc/v2.22.1"
```
Maintainers run this from an `ads-deploy` git checkout, not from the
installed copy in `site-packages`, which git doesn't track. The lock file
ships inside the `ads_deploy` package, and every later install of that
tool/version uses `pixi install --locked`, which fails if the lock and
manifest disagree instead of re-resolving. Run `--save-lock` again only when
pinning a new tool/version.

### Testing a fix that isn't on PyPI/conda-forge yet

To test an unreleased fix to a `pypi`-ecosystem tool (e.g. a pytmc fix not
yet tagged) in a real build, reinstall it into the provisioned toolenv from a
local checkout or git URL:
```
uv pip install --python <toolenv_root>/<tool>/<version>/.pixi/envs/default/python.exe --no-deps --force-reinstall <local-path-or-git-url>
```
e.g.
```
uv pip install --python C:\ProgramData\ads-deploy\toolenvs\pytmc\v2.22.1\.pixi\envs\default\python.exe --no-deps --force-reinstall C:\Users\yanns\Documents\pytmc
```
- `--python` targets the interpreter `ads-deploy build`/`lint`/etc. use.
- `--no-deps` leaves the toolenv's other pinned dependencies (`qtpy`,
  `PySide6`, ...) untouched.
- `--force-reinstall` overwrites the installed package.

This override is temporary. It doesn't change the toolenv's `pixi.toml` or
`pixi.lock`, so the next `ads-deploy install <tool>/<version> --force` (or a
manifest-drift rebuild) restores the pinned release. Once the fix is
released, pin that version normally. `conda`-ecosystem tools such as make
would need a different mechanism (a local conda channel), which hasn't been
needed or tested.

### Using pinned tools directly from a terminal (outside TwinCAT/VS)

`ads-deploy pathmunge` only prints the PATH fragment; a child process can't
change its parent shell's environment. `bootstrap.cmd` installs two wrapper
scripts next to `ads-deploy` for this:

```
C:\> pathmunge-activate pytmc make
C:\> pytmc --version

PS C:\> . pathmunge-activate.ps1 pytmc make
PS C:\> pytmc --version
```

Call the `cmd.exe` version directly by name (not via `cmd /c`), and
dot-source the PowerShell version (the leading `. `), so the PATH change
applies to your current shell.

Continuous integration
======================

GitHub Actions runs PCDS pre-commit and package checks on Linux, plus package
checks on Windows, for pushes, pull requests, and releases.
