## Option 1 -  Auto-Mount through Virtual Box Manager:
In case we enabled auto-mounting on creating a shared folder from the Virtual Box Manager those shared folders will automatically be mounted in the guest with mount point /media/sf_<name_of_folder>. To have access to these folders users in the guest need to be a member of the group vboxsf.

`sudo usermod -aG vboxsf userName`

**Note: The guest will need to restart to have the new group added.**

Source and further reading: [Virtual Box User Manual](https://www.virtualbox.org/manual/ch04.html#sharedfolders)

## Option 2 - Access to shared folders in Virtual Box:

By default, VirtualBox shared folders are created with read/write permission for the guest. This can be done from the command line on the host with:

`VBoxManage sharedfolder add "VM name" --name sharename --hostpath "C:\test"`

By adding the option --readonly we can restrict these for read-only access. 
Use the --transient option if you only want the shares to appear in the present session but not persistent for following sessions. There are some limitations for shared folders (see this question for details). If prerequisites are met we may mount these shared folders manually by running the following commands in the guest:

`mkdir /home/<user>/vboxshare`
`sudo mount -t vboxsf -o uid=1000,gid=1000 sharename /home/<user>/vboxshare ` 

Of course, we can also use different mount options to mount as read/only or mount with read access only to root.


## Install eclipse

https://linuxize.com/post/how-to-install-the-latest-eclipse-ide-on-ubuntu-18-04/

## Set default java on VM

https://computingforgeeks.com/how-to-set-default-java-version-on-ubuntu-debian/

## Install maven and setup path variables

https://linuxize.com/post/how-to-install-apache-maven-on-ubuntu-20-04/

## Install zsh and Oh-my-Zsh

https://vitux.com/ubuntu-zsh-shell/

## Create Desktop shortcuts

https://linuxconfig.org/how-to-create-desktop-shortcut-launcher-on-ubuntu-18-04-bionic-beaver-linux

## Powershell command to keep windows active

 `$WShell = New-Object -Com "Wscript.Shell"`

 `while (1) {$WShell.SendKeys("{SCROLLLOCK}"); sleep 60}`


## set the custom resolution to ubuntu
![image](https://user-images.githubusercontent.com/13967360/214354730-a4811975-d1a6-421b-919b-51824f1dbb26.png)
