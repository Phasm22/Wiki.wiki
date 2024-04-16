# Hardware and Network Setup
My lab environment is built on a robust and versatile hardware setup. The core components include a Cisco switch and four Dell Optiplex Micros.

## Cisco Switch
The backbone of my network is a Cisco 48-port Gigabit switch. This switch allows me to connect all my devices and ensure fast and reliable network communication between them utilizing VLANs. It provides the necessary bandwidth for my services and applications to run smoothly.

## Dell Optiplex Micros
I have four Dell Optiplex Micros in my setup:

One machine runs Ubuntu Core and is primarily used for logging and monitoring. I keep it separate from the lab network for troubleshooting purposes.

The other three machines run Proxmox. One of these hosts a Windows machine for miscellaneous tasks and OPNsense, which serves as our lab router. The remaining two are part of a Proxmox cluster.

<img src="https://github.com/Phasm22/Wiki/assets/92405484/2b08e233-bad8-4109-8164-1600bd34051a" width="400">

## Network Configuration
My network is configured to ensure optimal performance and security. Here's a brief overview of the network setup:

The Ubuntu Core machine is connected to the Cisco switch and communicates with all other devices on the network.
The three Proxmox machines are also connected to the switch. One of these machines has a USB to Ethernet adapter passed through to the OPNsense VM, allowing it to function as my lab router.
The Proxmox cluster machines host various services, including Pi-hole, PiVPN, a backup OPNsense VM, Nessus on a Windows VM, Homebridge, a Code Server, and a Windows Server 2022 for Active Directory.

![image](https://github.com/Phasm22/Wiki/assets/92405484/ac00d61f-8756-4421-8294-fac248420fe5)

In the following sections, we'll delve deeper into the setup and configuration of these machines and the services running on them.