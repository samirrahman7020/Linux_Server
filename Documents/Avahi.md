### <h1 style="color: #3498db;">Linux Server -- Avahi Setup</h1>

## 1. 31/12/2026

> [!IMPORTANT]
> This document tracks the configuration of Avahi, including enabling hostname resolution through mDNS and configuring network interfaces.

# 1.1 Initial Setup

- [x] Install the Avahi package.
- [x] Check the Avahi service status.
- [x] Test Avahi is working using `ping` 

* To do this, run the following commands
```bash
# Install Avahi
sudo apt install avahi-daemon

# Check service status
sudo systemctl status avahi-daemon

# Enable Avahi at startup
sudo systemctl enable avahi-daemon
```
![avahi_status](../Images/Avahi/avahi_1.png)
![avahi_ping](../Images/Avahi/avahi_ping.png)

# 1.2 Configuring Avahi on WSL and Server

- [x] Changed /etc/hosts in WSL
- [x] Changed Avahi config settings 

> [!CAUTION]
> During the installation and configuration of Avahi, I encountered issues resolving the mDNS hostname from WSL. The workaround was to manually map the server's Ethernet IP address to its mDNS hostname in WSL's `/etc/hosts` file.

![hosts](../Images/Avahi/hosts_config.png)


> [!NOTE]
> Following this, I changed the Avahi config settings to allow multiple interfaces. You can do this by editing the configuration file for Avahi -`/etc/avahi/avahi-daemon.conf`, then specify the allowed interfaces within the file.

![avahi_config](../Images/Avahi/avahi-config.png)

> [!TIP]
> You can view the network interfaces by using the command `ip a` or using `nmcli device status` if you have the **Network Manager** package installed. 
