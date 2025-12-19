#How to add Flatpak permission to __SysD Manager__

# Needed permissions
<table>
<tr><th>Description <th>Permission
<tr><td>
  User Unit Search Path <td>--filesystem=~/.config/systemd

_add the desired file path as needed_
<tr><td>
 External programs <td>--talk-name=org.freedesktop.Flatpak
</table>

## Flatseal
You can use [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) to add the needed permissions.

## Command line

If the application is installed for the user (not system-wide), use the --user flag to avoid requiring sudo:
```
flatpak override --user --talk-name=org.freedesktop.Flatpak --filesystem=~/.config/systemd io.github.plrigaux.sysd-manager
```
## Start the program with the permissions
```
flatpak run --talk-name=org.freedesktop.Flatpak --filesystem=~/.config/systemd io.github.plrigaux.sysd-manager
```

## Other useful commands

To view the current permissions __SysD Manager__
```
flatpak info --show-permissions io.github.plrigaux.sysd-manager
```

To reset all __SysD Manager__ permissions 
```bash
flatpak override --reset io.github.plrigaux.sysd-manager
```
