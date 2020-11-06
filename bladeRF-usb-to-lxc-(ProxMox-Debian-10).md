### Blade drivers and stuff...
I have installed it on both host and container.
https://github.com/Nuand/bladeRF.git
```bash
root@host:~# sudo apt-get install libusb-1.0-0-dev libusb-1.0-0 build-essential cmake libncurses5-dev libtecla1 libtecla-dev pkg-config git wget
root@host:~# git clone https://github.com/Nuand/bladeRF.git
root@host:~# cd ./bladeRF
root@host:~# cd host/
root@host:~# mkdir build
root@host:~# cd build
root@host:~# cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_UDEV_RULES=ON ../
```

### 1st.
Plug in you BladeRF and find the Major:Minor Numbers:
```bash
root@host:~# lsusb
[...]
Bus 002 Device 003: ID 2cf0:5246
[...]
```
Major Number is 2, Minor is 3 for me (Bus and Device). Yours will vary.

### 2nd.
Take a look at the /dev Filetree:
```bash
root@host:~# ls -l /dev/bus/usb/002/003
crw-rw---- 1 root plugdev 189, 130 Nov  6 10:49 /dev/bus/usb/002/003
```

Take note of the 189,130. Yours may differ. I'm not even sure what those numbers mean :/

### 3rd.
Edit the LXC Config file:
```bash
root@host:~# nano /etc/pve/nodes/host/lxc/100.conf
lxc.cgroup.devices.allow: c 189:130 rwm
lxc.mount.entry: /dev/bus/usb/002/003 dev/bus/usb/002/003 none bind,optional,create=file
```
You File will be in another Location.