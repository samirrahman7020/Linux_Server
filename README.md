<h1> 🖥️ Linux Server Project </h1>

## 📌 Summary
This project involves building and configuring a Linux server using Ubuntu Server, with the aim of developing practical skills in Linux system administration, networking and server security. 

To build this server, an old laptop was installed with the Ubuntu Server Operating system.

The goal is to build a secure and remotely accessible server that can be managed over a network, host services and eventually provide network file sharing between devices.

Throughout this project, I have been developing my understanding of Linux, server administration, network configuration and security by applying these concepts in a practical environment.

>[!IMPORTANT]
> This project is currently in progress and will be updated with further additions and technologies.
> To view more details about this project, visit the following documents:
>
> <div align="center"> 
> 
> | Documentation |
> |---|
> | 🔒 [Setup and Security](Documents/Setup_and_Security.md) | 
> | 📁 [Samba](Documents/Samba_Setup.md) | 
> | 🌐 [Pi-hole](Documents/Pihole.md) | 
> | 📡 [Avahi](Documents/Avahi.md) |
> </div>

## 🛠️ Features 
> [!NOTE]
> | Feature  | Description |
> | ------------- | ------------- |
> | 🐧 Ubuntu Server | Installed and configured Ubuntu Server 26.04.1 LTS |
> | 🔑 SSH Access | Configured remote server access using OpenSSH and Ed25519 SSH keys |
> | 🔒 SSH Hardening | Disabled password authentication and root login within SSH configuration |
> | 🛡️ UFW Firewall | Configured firewall rules to allow SSH connections and block external ports |
> | 🚨 Fail2Ban | Installed Fail2Ban to help protect against repeated failed login attempts and to block suspicious IP's |
> | 🔄 Automatic Updates and Kernel Maintenance | Enabled unattended security updates to keep the server protected and created custom aliases to streamline Linux processes |
> | 📁 Samba | Installed and configured Samba to enable shared folder access across a network |
> | <img src="https://cdn.jsdelivr.net/gh/glincker/thesvg@main/public/icons/pi-hole/default.svg" width="20" height="20" align="absmiddle" alt="Pi-hole" /> Pi-hole | Installed and configured Pi-hole for local DNS, ad blocking and DNS query monitoring |
> | 🐵 Avahi | Installed and configured Avahi for mDNS resolution and network device discovery | 

## ⚠️ Challenges and Solutions
> [!WARNING]
> You can find the solutions to any issues I encountered in the [Issues](/Issues/) folder


## 🎯 Next Steps and Improvements
 * This project can be improved by:
   - [ ] Adding an ethernet connection
   - [ ] Creating scripts to monitor system performance and usage

 * The **Next Steps** of this project include:
   - [ ] Configuring Network Infrastructure. Some ideas include creating a NFS and restricting access to trusted devices.
  

