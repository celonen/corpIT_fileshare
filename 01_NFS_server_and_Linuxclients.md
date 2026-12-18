# Instruction Manual - Clone NFS server and Linux clients manually
Make sure all your Vm:s are shutdown before you begin cloning.

## 1. Clone 1 server and 2 clients 
Open the Git Bash terminal in your host computer and type the following commands:

```bash
VBoxManage list vms

# Copy the name of the VM you want to clone and paste it in this command:
VBoxManage clonevm <"source_VM"> --name <"cloned_VM"> --basefolder <"your_path"> [i.e. "C:\VirtualBox VMs\Cloned VM"] --register

# Verify that your new VM exist:
VBoxManage list vms
```

## 2. Set up permanent ip addressess to your cloned server and clients
In the Git Bash terminal on your host computer, type `VBoxManage startvm <your_server_name>`. VirtualBox will automatically open another 
terminal for the newly cloned VM. Login with the same user and password credentials used in the VM you cloned. Type the following 
commands in the Virtualbox terminal:

```bash
# View your servers current ip address:
ip a

# Ping the ip address in the Command Prompt terminal on your host computer to see if it's taken or available:
ping <your_server_ip_address> [i.e. ping 192.168.56.10]


# Enable permanent ip address by typing these commands in the Virtualbox terminal:
sudo nmcli connection modify "enp0s3" ipv4.addresses <server_ip_address>/<CIDR-notation> [i.e. sudo nmcli connection modify "enp0s3" ipv4.addresses 192.168.56.10/24]
sudo nmcli connection modify "enp0s3" ipv4.gateway <192.168.56.1>
sudo nmcli connection modify "enp0s3" ipv4.dns <"192.168.56.11 192.168.56.13">
sudo nmcli connection modify "enp0s3" ipv4.method manual
sudo nmcli connection up "enp0s3"

# Change hostname:
sudo hostnamectl set-hostname <server_name>

# Document your permanent ip address and VM name:
sudo nano /etc/hosts <enter>

# Type your ip address and VM name, save (by pressing CTRL + O) and then exit the file (by pressing CTRL + X):
<server_ip_address> (tab) <server_name> [i.e. 192.168.56.10	corp_server]

# Open the Command Prompt terminal on your host computer and ping your server's ip address:
ping <server_ip_address>
```

Repeat the same steps for each client, but replace your `server ip address and name` with your `clients ip addresses and names`. Ensure that your clients ip addresses has the same gateway (the same first three digits), but unique last two digits). [i.e. server = 192.168.56.10, client1 = 192.168.56.11, client2 = 192.168.56.12] 

## 3. Configure SSH
In your server's Virtualbox terminal, type `nano ~/.ssh/config` and press `enter`. When you're inside the file, type your `hostname`, `user`, and `port`. Press `CTRL + O` to save and `CTRL + X` to close the file.

## 4. Change the newly cloned VM's name
In your server's Virtualbox terminal, type `nano ~/.bashrc` and press `enter`. Replace your old VM's name with your new <server_name> inside the PS1 line. Press `CTRL + O` to save and `CTRL + X` to close the file.

## 5. To view your updated name, type the following in the VirtualBox terminal

`source ~/.bashrc`

## 6. Modify your cloned VM's memory, cpu, and vram to save disk space 
In your host computers Git Bash terminal, type the following commands: 

```bash 
VBoxManage modifyvm <your_server_name> --memory 1024 --cpus 1 --vram 16

VBoxManage modifyvm <your_server_name> --graphicscontroller vmsvga --accelerate3d off
```

## 7. To verify that your VM is modified, type the following command

`VBoxManage showinfo <your_server_name> | grep -Ei 'memory|cpus|vram'`

## 8. Start your machine without the GUI and the new settings enabled 
Log out and type the following command in the Git Bash terminal on your host computer:

`VBoxManage startvm <your_server_name> --type headless`

## 9. SSH into your new VM 
Open either your host computers Git Bash terminal or SuperPuTTy's terminal and type the following command:

`ssh <your_server_name>`

## 10. Boot without unnecessary gnome features by typing the following command

`sudo systemctl set-default multi-user.target`

## 11. Install nfs utils by typing the following command

`sudo dnf install -y nfs-utils`

## 12. Create a symlink and enable nfs-server features by typing the following

`sudo systemctl enable --now nfs-server` 
 
## 13. Verify that it worked by typing the following command

`sudo systemctl status nfs-server` [It's okay if the status is <i>exited</i>, but it should be <i>activated</i>]

## 14. To set up NFS, type the following commands

```bash
cd /srv/
sudo mkdir -p /srv/nfs/corp_server/share
sudo chown $USER:$USER /srv/nfs/corp_server/share
ls
tree .
sudo nano /etc/exports


# Inside the file, type the command below, then press CTRL + O to save and CTRL + X to close the file:
/srv/nfs/corp_server/share <your_client_ip_adress>/<your_client_CIDR-notation>(rw,sync,no_subtree_check) [i.e. /srv/nfs/corp_server/share 192.168.56.11/24(rw,sync,no_subtree_check)]
```

## 15. Export the settings by typing the following command in the terminal
`sudo exportfs -ra`

## 16. To verify what was exported, type the following command

`sudo exportfs -v`

## 17. Allow SSH in your firewall settings 
This is needed to be able to mount your clients. In your terminal, type the following commands:

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --info-service=nfs
```

## 18. Install nfs utils on your clients
Log out and ssh into your client from your host computers Git Bash terminal or open a new terminal in SuperPuTTy and ssh into your client. Type the following command:

`sudo dnf install -y nfs-utils`

## 19. Set up the shared mnt directory by typing the following commands

```bash
sudo mkdir -p /mnt/nfs/corp_server/share
cd /mnt/
ls 
```
 
## 20. Mount your client to the shared NFS directory by typing the following

```bash sudo mount -t nfs <your_server_ip_address>:/<your_server_nfs_path> <your_client_mnt_path> [i.e. sudo mount -t nfs 192.168.56.10:/srv/nfs/corp_server/share /mnt/nfs/corp_server/share] 
sudo reboot
cd /etc 
sudo nano fstab

# Make the mount permanent by typing this inside the fstab file, then press CTRL + O to save and CTRL + X to close the file:
<your_server_ip_address>:/srv/nfs/corp_server/share /mnt/nfs/corp_server/share nfs defaults,_netdev 0 0 [i.e. 192.168.56.10:/srv/nfs/corp_server/share /mnt/nfs/corp_server/share nfs defaults,_netdev 0 0]

cd /mnt/nfs
ls -l
```

## 21. Add group access so both the server and clients can edit the shared files 
Start with the server by typing these commands inside the `srv` directory:

```bash 
sudo groupadd -g 2000 nfsusers 
sudo usermod -aG nfsusers <your_username> 
sudo chgrp -R nfsusers /srv/nfs/corp_server/share 
cd nfs 
ls -l 
sudo chmod -R 775 /srv/nfs/corp_server/share 
ls -l 
sudo chmod g+s share /srv/nfs/corp_server/share
ls -l 

# Log out (by typing exit) and in again (by typing ssh <your_server_name>) to activate the new settings

cd /srv/nfs/corp_server/share
touch test.txt
echo "Good day from server" >> test.txt
ls -l

# Open your clients terminal in SuperPuTTY and type these commands in your mnt directory:
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers <your_username>
ls
cd nfs/corp_server/share
ls
cat test.txt
nano test.txt

# Type this inside the test file, then press CTRL + O to save and CTRL + X to exit the file:
Good afternoon from client1

# Log out (by typing exit) and in again (by typing ssh <your_client_name>) to activate the new settings
cat test.txt
mkdir images

# Type this inside the test file, then press CTRL + O to save and CTRL + X to exit the file:
Good afternoon from client1

# Switch to your client2's terminal in SuperPuTTY and type these commands to view the newly created image directory:
ls
nano test.txt

# Type this inside the test file, the press CTRL + O to save and CTRL + X to exit the file:
Good evening from client2

# View the test file:  
cat test.txt  
```
