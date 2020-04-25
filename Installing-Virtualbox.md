## Linux
### Prerequisite
1. `sudo apt-get install iptables`

__Step 1__ : get latest virtualbox from their site 

https://www.virtualbox.org/wiki/Linux_Downloads

**Note** : each versions required different packages. 

as of 2020, ver 6.1.6, required `sudo apt-get install libqt5x11extras5 iptables`


__Step 2__ : get Oracle Extension pack

https://www.virtualbox.org/wiki/Downloads

__Step 3__ : install `VirtualBox`, for example;

```
sudo dpkg -i virtualbox-6.1_6.1.6-137129~Ubuntu~bionic_amd64.deb
```

__Step 4__ : create virtualbox;

```
VBoxManage createvm --name "YourVMNameHere" --register
```

__Step 5__ : create HDD name;
```
VBoxManage createhd --filename "YourHDNameHere" --size 102400
```

__Step 6__ : create Storage Controller;

```
VBoxManage modifyvm "YourVMNameHere" --ostype Windows2012_64 --memory 2048 --acpi on --ioapic on --vram 128 --accelerate3d off --nic1 nat --nictype1 82545EM --cableconnected1 on --audio alsa --audiocontroller ac97
```

__Step 7__ : create Storage Controller;

```
VBoxManage storagectl "YourVMNameHere" --name SATA --add sata --controller IntelAhci --bootable on
VBoxManage storagectl "YourVMNameHere" --name IDE --add ide --controller PIIX4 --bootable on
```
__Step 8__ : create Mount Them;
The location will most likely be in your home directory e.g. /home/ed/VirtualBox\ VMs/YourHDNameHere.vdi.

```
VBoxManage storageattach "YourVMNameHere" --storagectl SATA --port 0 --device 0 --type hdd --medium "/location/of/YourHDNameHere.vdi"

VBoxManage storageattach "YourVMNameHere" --storagectl IDE --port 0 --device 0 --type dvddrive --medium "/location/of/your/WindowsServer2012R2.iso"
```
__Step 9__ : activate the Remote Desktop server that will start when the VM starts up

```
VBoxManage extpack install /path/to/Oracle_VM_VirtualBox_Extension_Pack-4.3.0-89960.vbox-extpack
```
__Step 10__ : activate the Remote Desktop server that will start when the VM starts up

```
VBoxManage modifyvm "YourVMNameHere" --vrde on --vrdeport 3390 --vrdeaddress 0.0.0.0
VBoxManage modifyvm "YourVMNameHere" --natpf1 "winrdp,tcp,,3389,,3389"
```

If you’re using iptables, which I hope you are, you will also need to allow the connection through.
/sbin/iptables -A INPUT -p tcp -m tcp --dport 3390 -j ACCEPT

start the VM.
VBoxHeadless --startvm "YourVMNameHere" -e "TCP/Ports=3390" &

Microsoft Remote Desktop Connection tool to connect to the VM at your host server’s IP and port 3390 e.g. running 
"mstsc 102.134.142.13:3390"

Shutdown Windows Server and disable the vrde flag with the following.
VBoxManage modifyvm "YourVMServerName" --vrde off




Enable port 3389 in iptables. You may also want to add the line to your /etc/rc.local so it will recreate the firewall rule on system startup.

/sbin/iptables -A INPUT -p tcp -m tcp --dport 3389 -j ACCEPT

#! /bin/sh
# /etc/init.d/YourVMNameHere
# Edit these variables!

VMUSER=YourUsername
VMNAME="YourVMNameHere"

case "$1" in
  start)
    echo "Starting VirtualBox VM..."
    sudo -H -b -u $VMUSER VBoxHeadless --vrdp=off --startvm "$VMNAME"
    ;;
  stop)
    echo "Saving state of Virtualbox VM..."
    sudo -H -u  $VMUSER /usr/bin/VBoxManage controlvm "$VMNAME" savestate
    ;;
  poweroff)
    echo "Powering off Virtualbox VM..."
    sudo -H -u  $VMUSER /usr/bin/VBoxManage controlvm "$VMNAME" poweroff
    ;;
  *)
    echo "Usage: /etc/init.d/StartVM {start|stop|poweroff}"
    exit 1
    ;;
esac

exit 0


Add the init.d script to run at startup and stop before the rest of the server shuts down.
update-rc.d YourVMNameHere defaults 99 01


You can now start/stop/poweroff the server using the following commands

service YourVMNameHere start

service YourVMNameHere stop

service YourVMNameHere poweroff
