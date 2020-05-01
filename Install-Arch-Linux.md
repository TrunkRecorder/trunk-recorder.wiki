## Install requirements

Make sure your package lists are up to date:
```bash
sudo pacman -Syy
```
It is suggested to make sure your installed packages are up to date and to review the [Arch Linux documentation regarding upgrades](https://wiki.archlinux.org/index.php/System_maintenance#Upgrading_the_system):
```bash
sudo pacman -Syu
```
Most systems will already have `base-devel` group installed, if yours does not:
```bash
sudo pacman -S base-devel
```
Install the packages required to build Trunk Recorder:
```bash
sudo pacman -S cmake git boost gnuradio gnuradio-osmosdr libuhd
```

### Proceed to [building Trunk Recorder](https://github.com/robotastic/trunk-recorder/wiki/Building-Trunk-Recorder).