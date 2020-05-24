## Required Hardware
<strong>
1. A server or computer in addition to your personal machine
<br />
2. A USB flash drive with about 8GB space.
</strong>

## Installing Ubuntu

1. I chose to install Ubuntu Server 20.04 as I was previously was running Ubuntu Server 18.04 and determined that if I was going to do a fresh installation, it made sense to upgrade the OS.

2. I downloaded the Ubuntu Server ISO available on the [Ubuntu site](https://ubuntu.com/download/server).

3. Using rufus on windows 10 or Unetbootin for Mac, burn the ISO to the flash drive. (NOTE: I did not have much luck with unetbootin. It could be that I am running OSX Catalina but I could not get the flash drive to be bootable. I ended up just using my Windows 10 virtual box and using rufus.)

4. Boot into your server's bios and change the boot order to boot from the USB drive. You should then be guided through the installation of Ubuntu Server.

5. Given you downloaded Ubuntu server, you will not have any pre installed GUI and everything will be handled via the command line. I opted to layer a GUI on top of my Ubuntu Server and I will link instructions [here](https://linuxconfig.org/ubuntu-20-04-gui-installation).

6. Additionally, if you did not already during installation, install openSSH. This will be the only way for you to access the machine remotely from another computer.

`sudo apt install openssh-server`

7. Now, understand that the server is accessible via your home network, but it will not be from outside the network. To handle external access, you will need to port forward. On my network, provided by Comcast, they make it very simple to do [this](https://www.xfinity.com/support/articles/port-forwarding-xfinity-wireless-gateway). You will need to forward port 22 to your Ubuntu server.