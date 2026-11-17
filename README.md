# pac-up

A comprehensive update script for Arch Linux and derivatives, designed to streamline system maintenance. It can be run as an interactive one-shot, or unattended from cron with a config file, hooks, and logging. **pac-up** handles mirror optimization, Arch news, system package upgrades, AUR updates, config file merge reminders, cache management, orphaned package cleanup, and reboot notices. Built with flexibility and extensibility in mind, it supports colored output, interactive and non-interactive modes, custom pre/post/failure hooks, a full dry-run mode, and optional logging.

## Features
- **Mirror Optimization:** Uses reflector or pacman-mirrors with GeoIP default or custom countries. A new mirror list is only installed if it actually contains servers, and the previous one is kept as a backup.
- **Arch News Check:** Fetches the latest Arch Linux news headlines so you know what to expect before upgrading.
- **System Updates:** Runs `pacman -Syu` for repo packages.
- **AUR Support:** Updates AUR packages via yay or paru in interactive runs.
- **Config File Merge Reminders:** Lists `.pacnew` and `.pacsave` files waiting to be merged after each run.
- **Cache Cleaning:** Manages the pacman cache with paccache or basic cleanup, and removes partial downloads left by interrupted runs. Also cleans yay and paru build caches if present, including orphaned cache directories left behind after uninstalling either helper.
- **Orphan Cleanup:** Removes orphaned packages after you confirm the list. Unattended runs only list them unless you opt in.
- **Kernel Leftover Cleanup:** Removes module directories left behind by kernels that are no longer installed.
- **Reboot Notice:** Tells you when the running kernel has been upgraded and a reboot is needed.
- **AUR Helper (Re)install:** Installs or rebuilds yay or paru straight from the AUR (including the prebuilt `-bin` variants), breaking the catch-22 when an AUR helper is too broken to update itself.
- **Dry-Run Mode:** Preview all changes without modifying the system.
- **Extensible via Hooks:** Pre, post, and failure hooks in `/etc/pac-up.d` for customization.
- **Unattended-Friendly:** No prompts, plain output when not on a terminal, a run lock so overlapping runs can't collide, and a check for a running package manager before starting.
- **Resource Control:** Adjustable nice and ionice for non-interactive runs.
- **Logging:** Optional logs to `/var/log/pac-up.log`.

## Requirements
- `Arch Linux`-based system (e.g. Arch, Manjaro, EndeavourOS, etc.)
- `Bash` (launching it with `sh` re-runs it under bash automatically).
- `pacman` (core requirement).
- `Root` privileges (sudo or direct root), including for `--dry-run`.
- **Recommended:**
  - `pacman-contrib` (provides `checkupdates` for accurate dry runs, `paccache` for cache cleaning, and `pacdiff` for merging config files).
- **Optional:**
  - `reflector` or `pacman-mirrors` (for mirror optimization).
  - `paru` or `yay`, plus `sudo` (for AUR updates).
  - `curl` (for news checks).
  - `ionice` (for lower I/O priority in non-interactive mode).

## Installation
Download:

```bash
wget https://raw.githubusercontent.com/cwadge/pac-up/main/pac-up -O pac-up
```
Or clone the repo:

```bash
git clone https://github.com/cwadge/pac-up.git
cd pac-up
```

Make executable:
```bash
chmod +x pac-up
```

(Optional but recommended) Install System-Wide:

```bash
sudo mv pac-up /usr/local/sbin/pac-up
```

Or download + install all at once:
```bash
sudo wget https://raw.githubusercontent.com/cwadge/pac-up/main/pac-up -O /usr/local/sbin/pac-up && sudo chmod 755 /usr/local/sbin/pac-up
```

Then create the config file and hook directories:
```bash
sudo pac-up --install
```

## Usage
Run interactively:
```bash
sudo pac-up
```
Run non-interactively:
```bash
sudo pac-up --no-interactive
```

### Options
```
--no-interactive         Run without user interaction
--no-system-update       Skip system package updates
--no-cache-clean         Skip package cache cleanup
--no-orphan-cleanup      Skip orphaned package removal
--no-kernel-cleanup      Skip removing leftovers of removed kernels
--no-news                Skip Arch news check
--no-hooks               Skip running hook scripts
--no-optimize-mirrors    Skip optimizing the mirror list
--no-aur-update          Skip AUR updates
--interactive            Run the script in interactive mode
--aur-update             Apply AUR updates via specified user account (requires yay/paru)
--aur-user=USERNAME      Specify user for AUR updates (overrides config/detection)
--system-update          Update system packages
--cache-clean            Perform package cache cleanup
--orphan-cleanup         Cleanup orphaned packages (unattended runs only list
                         them unless ORPHAN_REMOVE_UNATTENDED=true)
--kernel-cleanup         Remove leftover module directories of removed kernels
--news                   Check the Arch news RSS feed
--hooks                  Run hook scripts
--optimize-mirrors       Optimize mirror list (reflector or pacman-mirrors)
--mirror-countries=LIST  Set countries for mirrors (e.g., "US,DE" for reflector, "United_States,Germany" for pacman-mirrors)
--mirror-count=NUM       Set number of mirrors for reflector (default: 10)
--dry-run                Show what would be done without making changes
--dry-run-hooks          Run hook scripts in dry-run mode (default; IS_DRY_RUN=true exported)
--no-dry-run-hooks       List hooks in dry-run mode without executing them
--help                   Display this help message

Maintenance actions (run instead of an update):
--install                Create the config file, hook directories and sample
                         hook where missing. Never overwrites anything.
--reset-config           Restore /etc/pac-up.conf to defaults. The current file is
                         backed up alongside it first; hooks are not touched.
--install-yay            Install or reinstall yay from the AUR (alias: --reinstall-yay)
--install-yay-bin        Install or reinstall prebuilt yay-bin; no Go toolchain
                         needed (alias: --reinstall-yay-bin)
--install-paru           Install or reinstall paru from the AUR (alias: --reinstall-paru)
--install-paru-bin       Install or reinstall prebuilt paru-bin; no Rust toolchain
                         needed (alias: --reinstall-paru-bin)
```
Command-line options override the config file.

### Configuration

Edit `/etc/pac-up.conf` (created by `sudo pac-up --install`). Every setting is documented inline. To start over, `sudo pac-up --reset-config` restores the defaults and saves your current file as `/etc/pac-up.conf.bak.<timestamp>`.

### Unattended Runs (cron)

With `--no-interactive` (or `INTERACTIVE=false` in the config), pac-up:

- runs pacman with `--noconfirm`;
- skips AUR updates, since AUR builds need a person to review them;
- lists orphaned packages instead of removing them, unless `ORPHAN_REMOVE_UNATTENDED=true` is set;
- runs at reduced CPU and I/O priority (`NICE_LEVEL`, `IONICE_CLASS`, `IONICE_LEVEL`);
- prints plain text without color codes when output isn't a terminal, so cron mail and logs stay readable;
- refuses to start if another pac-up run is in progress, or if another package manager (pacman, Pamac, an AUR helper, a software center) holds the pacman database lock.

Example `/etc/cron.d/pac-up`, running nightly at 4:30:
```
30 4 * * * root /usr/local/sbin/pac-up --no-interactive
```
Set `ENABLE_LOGGING=true` in the config to also keep a log at `/var/log/pac-up.log`. Failure hooks (see [Hooks](#hooks)) are a good place to send yourself a notification when an unattended run fails.

## Orphaned Packages

Orphans are packages installed as dependencies that nothing needs anymore (`pacman -Qtdq`). In interactive runs, pac-up shows the list and pacman asks for confirmation before removing them with `pacman -Rns`. Look the list over first: a package you use directly but that originally came in as a dependency shows up here too. Keep it with:
```bash
sudo pacman -D --asexplicit <package>
```
Unattended runs only list orphans by default. Once you're happy with what shows up, set `ORPHAN_REMOVE_UNATTENDED=true` to let cron remove them too.

## Kernels and Reboots

Arch kernels (`linux`, `linux-lts`, `linux-zen`, ...) are upgraded in place, so there are no old kernel packages to purge. pac-up never removes kernel packages. What can pile up are module directories in `/usr/lib/modules` left behind by kernels that are gone (depmod indexes, DKMS builds). With kernel cleanup enabled, pac-up removes only directories that no package owns, that don't belong to the running kernel, and that contain no kernel image or in-tree modules, so self-built kernels are left alone.

When the running kernel has been upgraded or removed, whether by pac-up or anything else, pac-up ends the run with a notice to reboot. Until you do, loading kernel modules (for example, plugging in new hardware) may fail. Dry runs say when a kernel update is pending.

On Manjaro, kernel series (`linux612`, `linux618`, ...) are installed side by side and managed with `mhwd-kernel` or Manjaro Settings Manager; pac-up leaves those choices to you.

## AUR Updates

With `--aur-update` (or `ENABLE_AUR_UPDATE=true`), interactive runs update AUR packages with paru or yay (`-Sua`, AUR packages only; repo packages were already upgraded by pacman). The helper runs as the AUR user, resolved from `--aur-user=`, `AUR_USER` in the config, or `$SUDO_USER`.

AUR helpers call `sudo pacman` to install what they build. For the duration of the AUR step only, pac-up grants the AUR user passwordless sudo for pacman alone, validated with `visudo`. The grant is removed as soon as the helper exits, on errors and interrupts too, and any grant left by a run that was killed outright is removed the next time pac-up starts.

## AUR Helper (Re)install

If yay or paru is broken (typically after a pacman update changes its library), it can't update itself through normal means. The install/reinstall options break this catch-22 by cloning the package from the AUR and building it with `makepkg`, without involving the broken helper:

```bash
sudo pac-up --reinstall-paru
sudo pac-up --reinstall-yay-bin
sudo pac-up --reinstall-yay --reinstall-paru
```

The `--install-*` and `--reinstall-*` names are aliases, since reinstalling and fresh-installing follow the same path.

How it works:
1. pacman installs `git`, `base-devel`, and the package's dependencies (as root).
2. The package is cloned and built with `makepkg` as the AUR user.
3. pacman installs the built package (as root). No sudo is involved.

**Source or prebuilt:** `yay` needs the Go toolchain to build and `paru` needs Rust, which can be several hundred MB if they aren't installed. The `-bin` variants are prebuilt and skip that. Build-only dependencies are installed as dependencies, so orphan cleanup can remove them afterwards.

**Switching variants:** `yay`, `yay-bin`, and `yay-git` conflict with each other (likewise for paru). If a different variant is installed, pac-up replaces it, but only after the new build has succeeded.

## Dry-Run Mode

Preview all changes before committing to them with `--dry-run`. This mode shows what would happen without modifying your system.

Pending updates are found with `checkupdates` (from `pacman-contrib`), which syncs a temporary copy of the package databases. Your real databases are never refreshed without an upgrade, which on Arch would set you up for a partial upgrade. Without `pacman-contrib`, the dry run lists the updates your local databases already know about, which may be out of date.

### What Gets Checked

- **Mirror Optimization:** Shows which mirror tool would be used and with what settings
- **Arch News:** Normal display (read-only operation)
- **System Updates:** Shows what would be upgraded (using `checkupdates`)
- **AUR Updates:** Shows available AUR updates (using `yay -Qua` or `paru -Qua`)
- **Config Files:** Lists `.pacnew` and `.pacsave` files waiting to be merged
- **Cache Cleaning:** Shows current pacman cache size and what paccache would prune. Also reports yay/paru cache sizes and what would be removed.
- **Orphan Cleanup:** Lists orphaned packages, and whether an unattended run would remove them
- **Kernel Leftovers:** Lists leftover module directories that would be removed
- **Reboot:** Says whether a kernel update is pending
- **Hooks:** Executed with `IS_DRY_RUN=true` exported so they can skip side effects; use `--no-dry-run-hooks` to list only

### Usage

Basic dry-run:
```bash
sudo pac-up --dry-run
```

Dry-run for specific operations:
```bash
# Preview system update only
sudo pac-up --dry-run --no-cache-clean --no-orphan-cleanup --no-kernel-cleanup

# Check what orphans and kernel leftovers would be cleaned
sudo pac-up --dry-run --no-news --no-system-update --no-cache-clean
```

### Hook Scripts

By default, hook scripts **are executed** during dry-run mode. Before any hooks run, pac-up exports `IS_DRY_RUN=true` into the environment so that hook scripts can detect dry-run mode and skip their own side effects:

```bash
#!/bin/bash
# Example hook with IS_DRY_RUN awareness

if [ "${IS_DRY_RUN:-false}" = "true" ]; then
    echo "[DRY-RUN] Would perform custom action"
    exit 0
fi

# Normal execution
echo "Performing custom action..."
```

If a hook runs during dry-run but contains no reference to `IS_DRY_RUN`, pac-up prints a warning to flag that it may not be dry-run-aware:

```
[WARNING] Hook '50-legacy-hook' does not check IS_DRY_RUN and may make unintended changes
```

To skip hook execution entirely during dry-run (listing hooks instead), use `--no-dry-run-hooks` on the command line or set `DRY_RUN_HOOKS=false` in `/etc/pac-up.conf`:

```bash
sudo pac-up --dry-run --no-dry-run-hooks
```

```
[INFO] Running pre hooks
[DRY-RUN] Would run hook: 00-example
[DRY-RUN] Would run hook: 50-custom-backup
```

### Example Output

```
$ sudo pac-up --dry-run
[INFO] Loading configuration from /etc/pac-up.conf
╔════════════════════════════════════════════════════════════════╗
║                 Exporting global variables...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Exporting: IS_DRY_RUN=true (for hook scripts)

╔════════════════════════════════════════════════════════════════╗
║             DRY-RUN MODE: no changes will be made              ║
╚════════════════════════════════════════════════════════════════╝

╔════════════════════════════════════════════════════════════════╗
║                 Running pre-update scripts...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running pre hooks
[INFO] Running hook: 00-example
[DRY-RUN] 00-example: would perform pre-update actions
╔════════════════════════════════════════════════════════════════╗
║                     Checking Arch news...                      ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Fetching latest Arch news...
 1. linux-firmware >= 20250613.12fe085f-5 upgrade requires manual intervention
 2. Plasma 6.4.0 will need manual intervention if you are on X11
 3. Transition to the new WoW64 wine and wine-staging
 4. Valkey to replace Redis in the [extra] Repository
 5. Cleaning up old repositories
╔════════════════════════════════════════════════════════════════╗
║                 Checking for system updates...                 ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Checking for available updates...
[DRY-RUN] Packages that would be upgraded (3 total):
firefox 145.0-1 -> 145.0.1-1
linux 6.17.7.arch1-1 -> 6.17.8.arch1-1
linux-headers 6.17.7.arch1-1 -> 6.17.8.arch1-1
╔════════════════════════════════════════════════════════════════╗
║             Checking for config files to merge...              ║
╚════════════════════════════════════════════════════════════════╝
[INFO] No .pacnew or .pacsave files to merge.
╔════════════════════════════════════════════════════════════════╗
║                     Checking cache size...                     ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Current package cache size: 2.3G
[DRY-RUN] Would keep the last 3 versions of each package (paccache -r): finished dry run: 14 candidates (disk space saved: 1.21 GiB)
[DRY-RUN] Found yay cache: /home/user/.cache/yay (4.1M)
[DRY-RUN] Would run: runuser -u user -- /usr/bin/yay -Sc --aur --noconfirm
[DRY-RUN] Found paru cache: /home/user/.cache/paru (30G)
[DRY-RUN] Would remove contents of: /home/user/.cache/paru/clone
[DRY-RUN] Would remove contents of: /home/user/.cache/paru/diff
╔════════════════════════════════════════════════════════════════╗
║               Checking for orphaned packages...                ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] No orphaned packages found
╔════════════════════════════════════════════════════════════════╗
║              Checking for old kernel leftovers...              ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] No leftovers from removed kernels
╔════════════════════════════════════════════════════════════════╗
║                      Dry-run complete...                       ║
╚════════════════════════════════════════════════════════════════╝
[DRY-RUN] Would sync buffers to disk
╔════════════════════════════════════════════════════════════════╗
║                 Running post-update scripts...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running post hooks
[INFO] Running hook: yt-dlp-update.sh
[DRY-RUN] Would update yt-dlp to 2025.10.22
[DRY-RUN] linux has an update pending; a reboot would be needed afterwards.
╔════════════════════════════════════════════════════════════════╗
║                           Finished.                            ║
╚════════════════════════════════════════════════════════════════╝
```

## Example Run
Here's what it looks like in action, including running a post-hook script:
```
[INFO] Loading configuration from /etc/pac-up.conf
╔════════════════════════════════════════════════════════════════╗
║                 Running pre-update scripts...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running pre hooks
╔════════════════════════════════════════════════════════════════╗
║                     Checking Arch news...                      ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Fetching latest Arch news...
 1. linux-firmware >= 20250613.12fe085f-5 upgrade requires manual intervention
 2. Plasma 6.4.0 will need manual intervention if you are on X11
 3. Transition to the new WoW64 wine and wine-staging
 4. Valkey to replace Redis in the [extra] Repository
 5. Cleaning up old repositories
╔════════════════════════════════════════════════════════════════╗
║                  Updating system packages...                   ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Updating package database and system...
:: Synchronizing package databases...
 core is up to date
 extra is up to date
 multilib is up to date
:: Starting full system upgrade...
 there is nothing to do
╔════════════════════════════════════════════════════════════════╗
║             Checking for config files to merge...              ║
╚════════════════════════════════════════════════════════════════╝
[INFO] No .pacnew or .pacsave files to merge.
╔════════════════════════════════════════════════════════════════╗
║                   Cleaning package cache...                    ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Keeping last 3 versions of cached packages...
==> no candidate packages found for pruning
[INFO] Cleaning yay cache (4.1M) as chris...

Build directory: /home/chris/.cache/yay
removing AUR packages from cache...
removing untracked AUR files from cache...
[INFO] Cleaning paru cache (30G)...
╔════════════════════════════════════════════════════════════════╗
║                 Removing orphaned packages...                  ║
╚════════════════════════════════════════════════════════════════╝
[INFO] No orphaned packages found.
╔════════════════════════════════════════════════════════════════╗
║              Cleaning up old kernel leftovers...               ║
╚════════════════════════════════════════════════════════════════╝
[INFO] No leftovers from removed kernels.
╔════════════════════════════════════════════════════════════════╗
║                   Syncing buffers to disk...                   ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Disk sync completed successfully.
╔════════════════════════════════════════════════════════════════╗
║                 Running post-update scripts...                 ║
╚════════════════════════════════════════════════════════════════╝
[INFO] Running post hooks
[INFO] Running hook: yt-dlp-update.sh
Latest version: stable@2025.10.22 from yt-dlp/yt-dlp
yt-dlp is up to date (stable@2025.10.22 from yt-dlp/yt-dlp)
╔════════════════════════════════════════════════════════════════╗
║                           Finished.                            ║
╚════════════════════════════════════════════════════════════════╝
```
(Normally output is color-coded, if the terminal supports it.)

## Hooks

If you want to extend pac-up's functionality, you can add custom scripts to:
- `/etc/pac-up.d/pre.d/` (before updates).

- `/etc/pac-up.d/post.d/` (after updates).

- `/etc/pac-up.d/fail.d/` (when a run aborts with a fatal error).

Run `sudo pac-up --install` to create these directories (with a sample hook in `pre.d`).

How hooks are run:
- Every executable file directly inside each directory runs, in lexical order. Prefix names with `NN-` to control the sequence (e.g. `10-snapshot`, `50-custom-backup`).
- Hooks named `NN-critical-*` (e.g. `00-critical-check`) abort the whole run if they exit non-zero; the failure hooks then run. Other hooks that fail produce a warning and the run continues.
- Hooks run with stdin redirected from `/dev/null`, so they must not wait for input.
- Anything in `EXPORT_VARS` (see `/etc/pac-up.conf`) is exported to hooks, along with `IS_DRY_RUN=true` during dry runs.

## Files

| Path | Purpose |
| ---- | ------- |
| `/etc/pac-up.conf` | Configuration |
| `/etc/pac-up.d/{pre,post,fail}.d/` | Hook scripts |
| `/etc/pacman.d/mirrorlist.bak` | Previous mirror list, kept when reflector writes a new one |
| `/etc/sudoers.d/99-pac-up-aur-<pid>` | Temporary sudo grant, present only during AUR updates |
| `/var/log/pac-up.log` | Log file (when `ENABLE_LOGGING=true`) |
| `/run/pac-up.lock` | Run lock |

## License

GNU General Public License v2.0 or later ([LICENSE](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)) - contributions must remain open-source.

## Contributing

You know the drill: fork, open an issue, or submit a pull request.

---

_A tool for maintaining Arch-based systems by Chris Wadge_
