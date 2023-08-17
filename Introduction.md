## Prerequisites and preliminary operations

<h4>Dongles DHCP configuration</h4>

auto3proxy requires that **each dongle has a unique CIDR with a /24 mask**, the CIDR is then loaded into the configuration XML and it is used by the service to identify the dongle and use it for a proxy on a specific port (more details in the following section).

Below an example of a E3372h-320 dongle with a CIDR equal to 192.168.10.0/24 set up.

![image](https://github.com/AndreaCincotta/auto3proxy/assets/48367624/44cc4b3b-867e-47a2-9a21-484db161300f)

<h4>Proxidize uninstall</h4>

If you have installed Proxidize, then proceed with its uninstall by running:

```bash
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/uninstall_proxidize/uninstall > uninstall
chmod u+x uninstall
sudo su
./uninstall
```

after the uninstall script runs to completion you can remove it and reboot:
```bash
rm uninstall
systemctl reboot
```

<h4>Package update and DNS</h4>

Make sure to update your system before proceeding with the installation by running:

```bash
sudo apt-get update
sudo apt-get upgrade
```
It is advisable to reboot after the update.

In order to take advantage of your proxy it is also necessary to have a proper DNS or dynamic DNS set up, this is not included with auto3proxy.