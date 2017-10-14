# Install Raspbian
This is detailed extensively elsewhere online, so I won't cover it here. But do it before you do anything else.

# Wifi
## Connect to existing network
Scan for wifi networks: `sudo iwlist wlan0 scan`

Open `wpa-supplicant`: `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

Then add the following network details:
```
network={
    ssid="network_name" # Name of the network
    psk="password"      # Password to connect to network
    priority=1          # In case you're connecting to more than one network
    id_str="network_id" # ID string, for setting static IPs later on
}
```
**Save and exit** with `ctrl + x`

## Optional: Configure manual IPs for specific networks
Open network interfaces: `sudo nano /etc/network/interfaces`

Add or change the following settings so that your **network interfaces** file looks like this:
```
allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

iface network_id inet static
    address 192.168.137.XX
    netmask 255.255.255.0
    gateway 192.168.137.1
    dns-nameservers 192.168.137.1
```
I chose IPs in the range 192.168.137.11 - 14 for my rovers, as I was connecting them to my Surface's wifi hotspot which forces the 192.168.137.XX address.

**Reboot** and open `resolve.conf`: `sudo nano /etc/resolv.conf`

Make sure the **nameserver **is correct, it should be `nameserver 192.168.137.1`

# Bluetooth
Bluetooth support should be available if you have an up-to-date Raspbian installation. The Pi 3 includes a Bluetooth chip. If you're using an older Pi, you may need additional drivers or a different package to connect to other devices.

Scan for available Bluetooth devices: ``hcitool scan``

Turn on bluetoothctl and search for devices. Make sure your device, such as a Bluetooth gamepad, is in pair mode.
```
sudo bluetoothctl
agent on
default-agent
scan on
```

You should see your device appear, with a MAC address in the form `XX:XX:XX:XX:XX`. To pair the device, enter `pair XX:XX:XX:XX:XX`. When it's been paired, trust it with `trust XX:XX:XX:XX:XX`, then connect to it with `connect XX:XX:XX:XX:XX`.

Provided you haven't tried to connect the device to any other Raspberry Pis, phones or computers, it should automatically connect to the Pi whenever you turn the device on. If you lose the connection, just run through the above steps again.
