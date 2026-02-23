# How to add Flatpak permission to __SysD Manager__

# Needed permissions

Here the list of needed permissions to fully use __SysD Manager__

<table>
<tr><th>Description <th>Rationale<th>Flatpack Permission
<tr><td>
  User Unit Path 
<td>To be able to read file content


_Any path can be added path as needed_
<td>
--filesystem=~/.config/systemd<br/>
--filesystem=/run/user<br/>
--filesystem=/run/systemd

<tr><td>Runs COMMAND outside the sandbox
  <td>Needed to save file or create directory with privilege elevation<td>--talk-name=org.freedesktop.Flatpak
</table>

# Adding needed permissions
To fully enjoy __SysD Manager__ packaged Flatpak, you can add the need permissions the following ways:

- Command line
- Flatseal

*__Note__: After adding permissions you need to restart the application.*

## 1 Command line

If the application is installed for the user (not system-wide), use the --user flag to avoid requiring sudo:
```
flatpak override --user --talk-name=org.freedesktop.Flatpak \
--filesystem=~/.config/systemd \
--filesystem=/run/user \
--filesystem=/run/systemd \
--filesystem=/var/log:ro \
io.github.plrigaux.sysd-manager 
```

## 2 Flatseal
You can use [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) to add the needed Flatpak permissions.

### Filesystem

<img src="https://raw.githubusercontent.com/wiki/plrigaux/sysd-manager/images/Flatseal%20filesystem%20screen.png" width="400px" alt="Flatseal filesystem"/>


### Session bus

<img src="https://raw.githubusercontent.com/wiki/plrigaux/sysd-manager/images/Flatseal%20Session%20bus%20screen.png" 
width="400px" alt="Flatseal Session Bus"/>

## 3 Executable arguments

If you don't want that the permissions persist, you can start __SysD Manager__ with the permissions as arguments
```
flatpak run --talk-name=org.freedesktop.Flatpak \
--filesystem=~/.config/systemd \
--filesystem=/run/user \
--filesystem=/run/systemd \ 
--filesystem=/var/log:ro io.github.plrigaux.sysd-manager
```

You may want to create a shell alias:
```
alias sysd-manager ="flatpak run --talk-name=org.freedesktop.Flatpak \
--filesystem=~/.config/systemd \
--filesystem=/run/user \
--filesystem=/run/systemd
--filesystem=/var/log:ro io.github.plrigaux.sysd-manager"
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
