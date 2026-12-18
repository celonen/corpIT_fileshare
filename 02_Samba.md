# Instruction Manual - Samba

## 1. Check what operating system you have by typing the following command
`cat /etc/os-release`

## 2. Install the Samba package by typing the following command
`sudo dnf install samba`

## 3. Verify the location of the installation with the following command:
`whereis samba`

## 4. Create a backup copy of the Samba configuration file by typing the following command
`sudo cp /etc/samba/smb.conf /etc/samba/samba.conf.mycopy`

## 5. Configure Samba settings for the shared folder with these commands

```bash
sudo nano /etc/samba/smb.conf

# Inside the nano file, type the following, then press <i>CTRL + O</i> to save and <i>CTRL + X</i> to close the file:
[samba]
	comment = corpIT share 
	path = /srv/smb/nfs/share
	available = yes
	valid users = @corpusers, corp_user1
	write list = corp_user1
	create mask = 0660
	directory mask = 0770
	read only = no
	writeable = yes
	browseable = yes
	public = no
	guest ok = no
```

## 6. Verify the Samba configuration by typing the following command
`sudo testparm`

## 7. Create a Samba user
Create a local Linux user account without a home directory (-M) and without a login shell (-s /sbin/nologin):

`sudo useradd -M -s /sbin/nologin <corp_user1>`

## 8. Add a new Samba user and password by typing the following command
`sudo smbpasswd -a <corp_user1>`		
	
## 9. Create a group for Samba users by typing the following commands

```bash
sudo groupadd <corpusers>

# Add the user to the group created in the previous step:
sudo usermod -aG <corpusers> <corp_user1>
```

## 10. Create the shared directory for Windows- and Mac-users
Make the share directory you referenced in <i>/etc/samba/smb.conf</i> if it doesn't already exist:

`sudo mkdir -p /srv/smb/nfs/share/`

```bash
<b>Note</b>

# If you run SELinux in <i>enforcing</i> mode, set the <i>samba_share_t</i> context on the directory so that SELinux allows Samba to read and write to it:
sudo semanage fcontext -a -t samba_share_t "/srv/smb/nfs/share(/.*)?"
sudo restorecon -Rv /srv/smb/nfs/share/
```

## 11. Setup group access to the share directory
Set the group for the share directory to be the group you created in a previous step for the Samba users:

`sudo chgrp -R <corpusers> /srv/smb/nfs/share/`

## 12. Setup permissions on the share directory
The following command sets full owner and group rights to the share directory:

`sudo chmod 2770 /srv/smb/nfs/share/`

## 13. Configure the firewall
Open the required ports and reload the firewall configuration using the firewall-cmd utility:

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload             
```

## 14. Start the Samba service by typing the following command
`sudo systemctl enable --now smb`

## 15. Verify Samba's status:
`systemctl status smb`

## 16. Create files inside the shared directory:
`touch Guidelines_Windowsusers.txt Guidelines_Macusers.txt`

## 17. Restart the Samba service for it to work on Windows:
`sudo service smbd restart`

## 18. Open `File Explorer` on your Windows computer, go to `This PC` and type the following in the path field and press enter:
`\\<samba_servers_ip_address>`

## 19. Login with your Samba username and password
