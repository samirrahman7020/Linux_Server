### <h1 style="color: #3498db;">Linux Server -- PiHole Setup</h1>

## 1. 27/12/2026

> [!IMPORTANT]
> * This document tracks the implementation of the Pi-hole DNS server. During this stage of the project, I learned how to install Pi-hole, configure local DNS records, understand DNS queries and monitor DNS activity through the web interface.

# 1.1 Initial Setup

- [x] Install the Pi-hole package.
- [x] Check the Pi-hole service status.

> [!NOTE]
> To install `PiHole` visit the following website https://docs.pi-hole.net/main/basic-install/
> Choose an installation method and follow the instructions provided

# 1.2 Admin Interface

- [x] Access the web interface
- [x] Allow access using ufw

Initially, I wasn't able to access the web application due to firewall settings. To solve this issue, I ran the following commands:
```bash
sudo ufw allow from SERVER_IP/24 to any port 53 proto udp
sudo ufw allow from SERVER_IP/24 to any port 53 proto tcp

sudo ufw allow from SERVER_IP/24 to any port 80 proto tcp
```
> [!WARNING]
> This allows port 53 on TCP/UDP and port 80 on TCP to receive network traffic on my server. Although there can be many security issues with exposing a port like this, because access is restricted to my local network (`SERVER_IP/24`), this provides an appropriate level of security for my home network setup.

- [x] Log in successfully

* Following this, I was able to access the web interface using `SERVER_IP/admin`. Log in using the provided password
* After a successful login, I changed the password using:
```bash
pihole -a -p
```
![pihole_dashboard](../Images/Pi-hole/pihole_dashboard.png)

# 1.3 Using Pi-hole DNS
 - [x] Configure adapter settings to use Pi-Hole DNS

> [!TIP]
> * Enter `Network and Sharing Centre` on **Control Panel** and select `Change adapter settings`
> * Select the correct adapter that you are using. Right click and navigate to `properties`
> * Because Pi-Hole is configured on IPv4, find `IPv4` in the adapter options and select `properties`
> * Configure so that DNS is obtained from `SERVER_IP` instead of it being obtained automatically

![dns_settings](../Images/Pi-hole/dns_adapter_settings.png)

* You can then test the functionality of the DNS server using the command `nslookup url`

![nslookup](../Images/Pi-hole/nslookup.png)

# 1.4 Local DNS and DNS Records

- [x] Explore DNS queries by devices on my network

* To access DNS queries, navigate to the Query Log section within the Pi-hole admin interface, where you can view DNS requests, their originating clients and their status. The interface also colour codes what domains are allowed and blocked.

![DNS_records](../Images/Pi-hole/dns_records.png)

- [x] Create a Local DNS entry and test its functionality

> * Navigate to the Local DNS section and then into `DNS Records`
> * Create a new entry for your record, with its Domain and associated IP

![Pihole_localdns](../Images/Pi-hole/local_dns_pihole.png)

> * Use `ping` to test connectivity

![local_dns_ping](../Images/Pi-hole/localdns_ping.png)

> [!TIP]
> This also allows you to use other applications and services with the IP, for example `Samba`

![Samba](../Images/Pi-hole/domain_name_for_samba.png)
