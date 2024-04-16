# Proxmox Machines
Three Dell Optiplex Micros in the lab run Proxmox, a powerful open-source server virtualization platform. These machines host a variety of virtual machines and services, contributing to the versatility and functionality of the lab.

## Proxmox Machine 1
The first Proxmox machine hosts a Windows virtual machine and OPNsense.

![image](https://github.com/Phasm22/Wiki/assets/92405484/337148ce-3902-4d9f-aba0-f8d2ddacd0dc)

## Windows VM
This virtual machine is used for various lab tasks. It provides a familiar and flexible environment for testing, development, and other tasks such as coding in Rstudio and troubleshooting. I connect using RDP, which has been the most reliable connection. I've tried Spice and some other clients, but they don't compare. Rstudio is used to code statistics.

## OPNsense
OPNsense, a powerful open-source firewall and routing platform, is also hosted on this machine. A USB to Ethernet adapter is passed through to the OPNsense VM, allowing it to function as the lab's router.
- OPNsense is also configured with Telegraf for metrics collection, providing valuable insights into its performance and operation. Influx is used in conjunction with Telefraf because of its high write and query speeds, which are crucial for handling time-series data like the metrics collected by Telegraf.
- In this setup, Graylog is used to aggregate and analyze log data from various parts of the system. This complements the metrics collected by Telegraf and stored in InfluxDB, providing a more comprehensive view of system operation. 

![image](https://github.com/Phasm22/Wiki/assets/92405484/dbf737d7-32d4-4ccb-b707-690032b451e6)

## Proxmox Cluster
The other two Proxmox machines form a cluster, providing a highly available and resilient environment for hosting additional services. The cluster hosts various services, including Pi-hole, PiVPN, a backup OPNsense VM, Nessus on a Windows VM, Homebridge, a Code Server, and a Windows Server 2022 for Active Directory. Each service is detailed in the "Services on Proxmox Cluster" section.

In the future, a Network-Attached Storage (NAS) will be added to the cluster for high availability, further enhancing the lab's resilience and reliability.

