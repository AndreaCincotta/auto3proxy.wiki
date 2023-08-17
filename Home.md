## Prerequisites

auto3proxy requires that each dongle has a **unique CIDR with a /24 mask**, the CIDR is then loaded into the configuration XML and it is used by the service to identify the dongle and use it for a proxy on a specific port (more details in the following section).

Below an example of a E3372h-320 dongle with a CIDR equal to 192.168.10.0/24 set up.

![image](https://github.com/AndreaCincotta/auto3proxy/assets/48367624/44cc4b3b-867e-47a2-9a21-484db161300f)

In order to take advantage of your proxy it is also necessary to have a proper DNS or dynamic DNS set up.

Make sure to update your system before proceeding with the installation by running:
```bash
sudo apt-get update
sudo apt-get upgrade
```