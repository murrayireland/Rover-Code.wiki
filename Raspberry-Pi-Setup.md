# Install Raspbian
This is detailed extensively elsewhere online, so I won't cover it here. But do it before you do anything else.

# Wifi
Connect to existing network
	1. Scan for wifi networks
		a. sudo iwlist wlan0 scan
	2. Add network details to wpa-supplicant
		a. sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
		b. network={    ssid="SPROGnet"    psk="sprog2017"    priority=1    id_str="sprogstation"}
		c. network={    ssid="SuperSporkman"    psk="1987sandwich"    priority=2    id_str="surface"}
		d. Save and exit
	3. Configure IP address to be manual for the chosen network
		a. sudo nano /etc/network/interfaces
		b. allow-hotplug wlan0iface wlan0 inet manualwpa-roam /etc/wpa_supplicant/wpa_supplicant.confiface surface inet static    address 192.168.137.XX    netmask 255.255.255.0    gateway 192.168.137.1    dns-nameservers 192.168.137.1iface sprogstation inet static    address 192.168.137.XX    netmask 255.255.255.0    gateway 192.168.137.1    dns-nameservers 192.168.137.1
	4. Reboot and make sure resolve.conf has the correct nameserver
		a. sudo nano /etc/resolv.conf
		b. nameserver 192.168.137.1

Bluetooth
	1. Scan for available Bluetooth devices
		a. hcitool scan
	2. Pair, trust and connect to bluetooth device
		a. sudo bluetoothctl
		b. agent on
		c. default-agent
		d. scan on
		e. pair XX:XX:XX:XX:XX
		f. trust XX:XX:XX:XX:XX
		g. connect XX:XX:XX:XX:XX

File Sharing
How-To: Share a folder with a Windows computer from a Raspberry Pi - Raspberry Pi HQ
	1. Install Samba
		a. sudo apt-get install samba samba-common-bin
	2. Configure Samba
		a. sudo nano /etc/samba/smb.conf
	3. Ensure following parameters are set
		a. workgroup = WORKGROUP
		b. wins support = yes
	4. Add following to bottom of file
		a. [PiShare]comment=Raspberry Pi Sharepath=/home/pibrowseable=Yeswriteable=Yesonly guest=Nocreate mask=0777directory mask=0777public=No
	5. Set up Samba password for user pi
		a. sudo smbpasswd -a pi
		b. Enter password twice

Git
	1. Make git folder and clone repository to it
		a. cd ~
		b. mkdir git
		c. cd git
		d. git clone https://github.com/murrayireland/Rover-Code.git
	2. Enter username and password
	3. Generate SSH key to access repository without password
		Generating a new SSH key and adding it to the ssh-agent - GitHub Help

RDP
	1. Remove junk
		a. sudo apt-get remove xrdp vnc4server tightvncserver
	2. Reinstall tightvncserver and xrdp
		a. sudo apt-get install tightvncserver
		b. sudo apt-get intall xrdp
	
Video Streaming
	1. Install VLC
		a. sudo apt-get install vlc
