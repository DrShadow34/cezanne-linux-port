# storage-info

What fills the disks, the way a phone's storage page shows it: one bar for the
used space and a list of categories, each opening the folders, files, apps or
caches behind it. On btrfs it also measures what the files really take on disk
(compression), per category, folder and compression method.

It started as `cezanne-storage`, the storage page of the
[Redmi K30 Ultra Linux port](https://github.com/DrShadow34/cezanne-linux-port);
this is the same app for any Arch Linux machine. The window adapts: two panes
side by side on a desktop, one at a time on a phone in portrait.

## What it shows

**System** — the root file system and what is mounted into it (`/home`, `/boot`, …):

| Category | What is counted |
|---|---|
| Apps | packages with a launcher (size from pacman), their data in `~/.config`, `~/.local/share`, `~/.<app>`, `/opt`, Flatpak |
| Games | Steam's library: `steamapps/common` and the Proton prefixes |
| Images, Videos, Audio, Documents & other | files of the home folder outside hidden folders, by extension |
| Cache | `~/.cache`, cache folders inside app data, Steam's shader and download caches, `/var/cache`, `/var/tmp` (per-app caches can be cleared) |
| Trash | the trash (can be emptied) |
| System | everything else: packages, `/etc`, `/var`, `/boot` |

**Every other drive** (a second SSD, a USB disk) gets a tab of its own, named by
its label or disk model: Games (Steam libraries on it), the four file types,
Steam's caches, its trash, and a *Folders* page with the drive's top folders by size.

Not walked: virtual and network file systems, second views of files already
counted (bind mounts, the top of a btrfs whose subvolumes are mounted), and
snapshots (snapper's `.snapshots`, Timeshift's folder).

## Size on disk (btrfs compression)

Sizes are the files' allocated sizes before compression, as `du` reports them.
What they take on disk is in btrfs' extent items, which only root may read (as
`compsize` does). On a btrfs volume the app offers **Measure Space on Disk**: it
runs its scan workers through `pkexec`, which asks for an administrator's
password. Every page then shows the size on disk and its share, and a
*Compression* page sums it up by category and method (zstd, LZO, zlib, none).

The password prompt comes from the session's polkit authentication agent.
GNOME and KDE run one; a bare compositor (niri, sway, Hyprland) needs one
started, e.g. `systemctl --user enable --now hyprpolkitagent.service` or
`/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1` at startup.
Without it the measurement is refused at once.

The root workers only send back totals, and the names of the largest files only
from folders the calling user can list anyway.

To measure without being asked each time (as the phone does), allow the action
for your session in `/etc/polkit-1/rules.d/50-storage-info.rules`:

```js
polkit.addRule(function(action, subject) {
    if (action.id == "io.github.drshadow34.storage-info.scan" &&
        subject.local && subject.active && subject.isInGroup("wheel"))
        return polkit.Result.YES;
});
```

## Install

```sh
makepkg -si
```

Dependencies: `python`, `python-gobject`, `gtk4`, `libadwaita` (1.7 or newer),
`pacman`; optionally `polkit` for the sizes on disk.

To try it without installing, run `./storage-info` (sizes on disk need the
installed copy: the polkit action names `/usr/bin/storage-info`).

Keys: `Ctrl+R` / `F5` recalculate, `Ctrl+Q` quit.

## Licence

MIT, see [LICENSE](LICENSE).
