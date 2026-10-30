This page is regarding different issues that be fixed by some interventions.

# D-bus connections issue

Since Sysd Manager passed to zbus v6 (the dbus communication library), some users were not able to retrieve any units. Beside the fact that the main developer likes to code with bleeding edge librairies, zbus 6 requires xdg-dbus-proxy 0.1.6+. 

For you information

> xdg-dbus-proxy is a filtering proxy for D-Bus connections. It was originally part of the flatpak project, but it has been broken out as a standalone module to facilitate using it in other contexts.

Then the connection issue is happening on distros using Flatpak with xdg-dbus-proxy < 0.1.6. Anyone using Flatpak on Ubuntu 24.04, Mint 22 or Pop!_OS 24.04 might encounter this issue. 

## Workaround
By pass the proxy by granting access to __session-bus__ and to __system-bus__ 

### Workaround 1: Command line

Add those 2 arguments ```--socket=system-bus --socket=session-bus``` in your command line. As example:

```
flatpak override --user --socket=system-bus --socket=session-bus io.github.plrigaux.sysd-manager
```

### Workaround 2: Flatseal

Just set on the __D-bus session bus__ and the __D-bus system bus__ switches in the Socket section.
