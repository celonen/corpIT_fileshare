# Instruction Manual - Samba fileshare service

## 1. Install the Samba package by typing the following command
`sudo dnf install samba`

## 2. Enable the Samba package by typing the following command
`sudo systemctl enable smb`

## 3. Start the Samba service by typing the following command
`sudo systemctl start smb`

## 4. Verify Samba's status by typing the following command
`sudo systemctl status smb`

## 5. Create the shared folder for Windows- and Mac-users
`sudo mkdir -p /srv/nfs/corp_server/share`

## 6. Create a group for Samba users by typing the following commands
```bash
sudo groupadd smbgroup
sudo chown -R root:smbgroup /srv/nfs/corp_server/share
sudo chmod -R 2770 /srv/nfs/corp_server/share
```

## 7. Add a new Samba user by typing the following command
`sudo useradd -m <username>`

## 8. Add a password to the newly created users by typing the following command
`sudo passwd <username>`

## 9. Configure user and password permissions for Samba groups by typing the following commands
```bash
sudo usermod -aG smbgroup corpusers
sudo smbpasswd -e corpusers
sudo smbpasswd -e corpusers
```

## 10. Configure Samba settings for the shared folder with these commands

```bash
sudo nano /etc/samba/smb.conf

# Inside the nano file, type the following, then press CTRL + O to save and CTRL + X to exit the file:
[samba]
	comment = corpIT share 
	path = /srv/nfs/corp_server/share
	browseable = yes
	writeable = yes
	valid users = @smbgroup
	create mask = 0660
	directory mask = 2770
```

## 11. Verify the Samba configuration by typing the following command
`testparm`

## 12. Restart the Samba service for it to work on Windows:
`sudo systemctl restart smb`

## 13. Open `File Explorer` on your Windows computer, go to `This PC` and type the following in the path field and press enter
`\\corp_servers_ip_address>`

## 19. Login with your Samba username and password
