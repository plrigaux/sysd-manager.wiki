


__1 Fetch the list of units on the user session bus__
```
RUST_LOG="info"  sysd-manager  --user --test unit_list
```
__2 Fetch the list of units on the system bus__
```
__RUST_LOG="info" sysd-manager  --system --test unit_list__
```

dbus-send equivalent
```
dbus-send --system --print-reply --dest=org.freedesktop.systemd1 /org/freedesktop/systemd1 org.freedesktop.systemd1.Manager.ListFiles
```
__3 Fetch the list of unit files on the user session bus
```
RUST_LOG="info" sysd-manager --user --test unit_file_list 
```
__4 Fetch the list of unit files on the system bus__
```
RUST_LOG="info" sysd-manager --system --test unit_file_list 
```
dbus-send equivalent
```
dbus-send --system --print-reply --dest=org.freedesktop.systemd1 /org/freedesktop/systemd1 org.freedesktop.systemd1.Manager.ListUnitFiles
```
