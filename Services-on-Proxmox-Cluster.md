# Services on Proxmox Cluster
The Proxmox cluster, consisting of two Dell Optiplex Micros, hosts a variety of services that contribute to the functionality and versatility of the lab. Here's a brief overview of the services running on the Proxmox cluster:

## Pi-hole
Two instances of Pi-hole are running on the cluster. Pi-hole is a network-wide ad-blocking application. One instance serves the lab network, while the other serves the home network. You can add a custom blocklist for extra protection. So, a network-wide ad block in combination with a browser-level app like uBlock offers maximum protection when on the internet.
![image](https://github.com/Phasm22/Wiki/assets/92405484/a2423858-f253-404d-8c56-e41a21e2461f)

## PiVPN
PiVPN, essentially a WireGuard VPN server, also runs on the cluster. This allows secure remote access to the lab from anywhere. It is only CMD but offers QR codes to add client devices easily. Having the WireGuard app makes connecting seamless. On my iPhone, I can connect using Siri, and on a laptop, a hotkey can be configured, so the accessibility is excellent.

## OPNsense Backup VM
A backup VM for OPNsense is set up on the cluster. If the primary OPNsense machine fails, this VM can take over its duties, ensuring uninterrupted network routing and firewall services.

## Nessus on Windows VM
A Windows VM running Nessus is set up for vulnerability scanning. Nessus scans the network for vulnerabilities weekly, helping maintain lab security.
![image](https://github.com/Phasm22/Wiki/assets/92405484/21b0536e-ea5f-46c5-8204-bad7b8fc35e7)

## Homebridge
Homebridge, a lightweight NodeJS server that emulates the iOS HomeKit API, also runs on the cluster. A USB to Ethernet adapter is passed through to Homebridge, allowing it to operate on the same network and a
void complex configuration.

![Untitled design (4)](https://github.com/Phasm22/Wiki/assets/92405484/d0d1519a-8115-47ca-a10b-de23503b70d3)

## Code Server
A code server is set up to provide a safe coding environment and reduce excess usage on the laptop. It runs a GitHub tunnel for easy and secure code access and management. This is also helpful because all the traffic is literally in an HTTP tunnel.

![image](https://github.com/Phasm22/Wiki/assets/92405484/9911c86f-8f19-4401-b954-ff43364b0bd8)

Windows Server 2022
A Windows Server 2022 VM is also part of the cluster. Although it still needs to be set up, the plan is to use it as an Active Directory server.

Each service plays a unique role in the lab, contributing to its functionality, security, and convenience.