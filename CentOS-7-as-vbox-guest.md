# Preparations in vbox

- Use latest (currently 4.3.18) vbox software
- Create virtual machine
- Add network devices as required

# Install CentOS

- Download Centos iso and mount for vm
- 
- update system
```bash
  yum upgrade
  reboot
```

# VBox guest addtions

- Install required software
```bash
  yum install bzip2 kernel-headers kernel-devel gcc
```
- Vbox menu: Devices -> Insert Guest Additions CD image
- mount
```bash
  mount /dev/cdrom /mnt
  /mnt/VBoxLinuxAdditions.run
  umount /mnt
```



