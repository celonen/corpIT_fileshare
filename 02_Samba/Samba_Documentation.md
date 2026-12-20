# Samba and Windows Integration

## Objective
Enable Windows and Linux clients to access CorpIT's centralized file-sharing infrastructure.

## Technology
Samba implements the SMB protocol on Linux, enabling file sharing between different operating systems.

NFS and Samba provide access to the same centralized directory:

`/srv/nfs/corp_server/share`

This eliminates the need to synchronize separate file copies between systems.

## Installation
The following packages are installed on corp_server:

`sudo dnf install samba`

The Samba configuration is located in:

`etc/samba/smb.conf`

The SMB service is enabled and started using:

`sudo systemctl enable --now smb`

This ensures that the service starts automatically after a system reboot.

## Authentication
Samba maintains a separate authentication database.

A new Samba user is registered using:

`sudo useradd -m <username>`

A password is added to the newly created user with the command:

`sudo passwd <username>`

## Permissions
Samba uses the `corpusers` group for access control.

Anonymous access is disabled.

Files and directories are created with group-based permissions to ensure consistent access across NFS and SMB clients.

For instance, `corpadmins` has administrator permissions while `corpusers` has restricted access to shared files to ensure the principle of least privilege and help prevent unauthorized access to corporate data.   

User and password permissions for Samba groups are configured with the following commands:

```bash sudo usermod -aG smbgroup corpusers 
sudo smbpasswd -e corpusers 
```

## Security
- SMB3 as the minimum protocol version
- Mandatory SMB encryption
- Anonymous access disabled
- TCP port 445 restricted to the Windows host
- SELinux remains in enforcing mode
- Group-based file permissions
- No passwords stored in the Git repository

![Samba Configuration p.1](screenshots/samba_configuration.png)

![Samba Configuration p.2](screenshots/samba_conf_nano_file.png)

## Windows Connection
The network share is accessible through:

`\\192.168.56.10\`

The shared files can then be accessed through `Windows File Explorer -> This PC -> path field`.

![Samba access on Windows p.1](screenshots/shared_files_samba_windows.png)

![Samba access on Windows p.2](screenshots/shared_files_samba_windows2.png)

## Verification
The following tests are used to verify functionality:

- Create files from the Windows host
- Verify file accessibility from corp_server
- Verify file accessibility from corp_client1
- Verify file accessibility from corp_client2
- Modify files from Linux and verify changes from Windows
- Verify file permissions and access restrictions
- Verify that the SMB service starts after a reboot

Active Samba sessions are verified using:

`sudo smbstatus`

The Samba configuration is validated using:

`sudo testparm -s`

The service status is verified using:

 `systemctl is-active smb`

## Conclusion
The solution is designed to provide centralized, secure and cross-platform file sharing for Linux and Windows without relying on external cloud services.

Combining NFS and Samba provides a flexible foundation for improved IT sovereignty and greater control over corporate data.
