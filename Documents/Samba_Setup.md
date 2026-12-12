### <h1>Linux Server -- Samba Setup</h1>
## 1. 12/12/2026

> [!IMPORTANT]
> * This document tracks the Samba file server that has been implemented. In this section of the project, I learned how to install Samba, allow access to a share through a network, access it through Windows and configuring user permissions for directories.

# 1.1 Initial Setup
**Status:** <span style="color:green"> Complete</span>

 - [x] Install the Samba Package
 - [x] Check the Samba Daemon status
       
![samba_Status](../Images/Samba/smbd_status.png)

> [!NOTE]
> * Install the Samba package using the following commands:
> ```bash
> sudo apt install samba
> ```
> * Then check it's status using:
> ```bash
> sudo systemctl status smbd
> ```

# 1.2 Creating the Directory
**Status:** <span style="color:green"> Complete</span>
Firstly, a share must be configured in the server.

- [x] Create a directory using mkdir
```bash
mkdir Test
```
- [x] cd into the directory and get the file path using pwd. Note the file path of the directory.
```bash
cd Test
pwd
```


# 1.3 Create a group for Samba Users
> [!TIP]
> It is a good idea to create a group for a specific share to allow for easier management, improved security and scalability.

- [x] Create the group for the share
```bash
sudo groupadd --system smbgroup
```
- [x] Add the required user to the group
```bash
sudo usermod -aG smbgroup username
```
- [x] Change the permissions of the directory and allow access for the group
```bash
sudo chown srahman02:smbgroup /FilePath
sudo chmod 755 /FilePath
```

# 1.4 Edit the configuration file and enable firewall

> [!WARNING]
> When editing the configuration file, only change what is required. In addition, ensure the proper security measures required for your share are added correctly.

- [x] Open the configuration file for Samba using a text editor:
```bash
sudo nvim /etc/samba/smb.conf
```
- [x] Create the configuration for your share and save
```bash
[Samir]
    comment = A comment of your share
    path = /FilePath
    writeable = yes
    browsable = yes
    valid users = @smbgroup
    guest ok = no
```
![Samba_Config](../Images/Samba/samba2.png)

- [x] Reload the samba service:
```bash
sudo systemctl reload smbd
```

- [x] Enable Samba in ufw
```bash
sudo ufw allow samba
```
- [x] Run ufw status to verify
![Samba_ufw] (../Linux_Server/Images/Samba/sudo_ufw_status.png)

* ```valid users ``` and ```guest ok``` have been set to the group created and ```no```. This was done to ensure that users must authenticate themselves to access the share.
> [!TIP]
> You could also add ```hosts allow``` and ```hosts deny``` to only allow access from certain IP's. However, my requirements included access from any IP, so this was not added.

# 1.5 Access from Windows
To access the share from windows, follow the next steps

- [x] Access the Samba share by entering the server IP into File Explorer
- [x] Map the Network drive onto your device after you have confirmed you can access it

 ![Samba Share](../Images/Samba/samba_share.png)
