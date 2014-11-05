# Preparations in vbox

- Use latest (currently 4.3.18) vbox software
- Create virtual machine
- Add network devices as required _(to be recognized by Centos installer)_

# Install CentOS

- Download Centos ISO and insert (Settings -> Storage)
- On the "Installation summary" screen
 - let Software Selection at the default (Minimal Install)
 - add and prioritize national keyboard
 - activate network adapters
 - set hostname
 - set timezone and activate ntp _(requires active network)_
 - adapt Installation Destination as required _(defaults work fine)_
- Begin installation
- Set root password, add user
- After first boot, login as root and update system
```bash
  yum upgrade
  reboot
```

# VBox guest addtions

- Install required software
```bash
  yum install bzip2 kernel-headers kernel-devel gcc
```
- Insert (Devices -> Insert Guest Additions CD image) and mount ISO, run install
```bash
  mount /dev/cdrom /mnt
  /mnt/VBoxLinuxAdditions.run
  umount /mnt
```
