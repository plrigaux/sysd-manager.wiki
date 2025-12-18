#How to add Flatpak permission to SysD Manager

## Flatseal

## Command line


```
flatpak run --talk-name=org.freedesktop.Flatpak --filesystem=~/.config/systemd io.github.plrigaux.sysd-manager
```

To view the current permissions for an application, use:
```
flatpak info --show-permissions io.github.plrigaux.sysd-manager
```
