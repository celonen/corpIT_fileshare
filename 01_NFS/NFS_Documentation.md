# NFS Server and Linux Clients Documentation

## Objective
Establish a centralized internal file-sharing solution for CorpIT using Network File System (NFS). The solution enables multiple Linux clients to access the same centralized storage without relying on external cloud services.

## Infrastructure

| Machine | IP Address | Role |
|---|---|---|
| corp_server | 192.168.56.10 | NFS server |
| corp_client1 | 192.168.56.11 | Linux NFS client |
| corp_client2 | 192.168.56.12 | Linux NFS client |

- <b>Operating system:</b> Oracle Linux 10.2
- <b>Virtualization:</b> Oracle VirtualBox
- <b>Administration:</b> SSH and Git Bash
- <b>Configuration:</b> Manual deployment
- <b>File-sharing protocol:</b> NFS

## Installation
Static IP addresses ensure consistent communication between the server and clients. The virtual machines are manually deployed and configured using Oracle VirtualBox. Each virtual machine uses two network adapters:

- NAT for internet access and software updates
- Host-only networking for internal communication and file sharing.

The virtual machines are started in the following order:

1. corp_server
2. corp_client1
3. corp_client2

The required NFS package is installed on all three Linux machines with the command:

`sudo dnf install -y nfs-utils`

## NFS Server
The nfs-utils package provides the required NFS services and administration tools. The centralized shared directory is:

`/srv/nfs/corp_server/share`

TCP port 2049 is restricted to the two authorized Linux clients.

The NFS service is enabled and started using:

`sudo systemctl enable --now nfs-server`

The NFS exports are applied using:

`sudo exportfs -rav`

This ensures that the NFS service starts automatically after a system reboot.

![NFS Exports p.1](screenshots/nfs_exports1.png)

![NFS Exports p.2](screenshots/nfs_exports2.png)

![NFS Exports p.3](screenshots/nfs_exports3.png)

![NFS Exports p.4](screenshots/nfs_exports4.png)

## NFS Clients
The centralized shared directory is mounted on both Linux clients at:

`/mnt/nfs/corp_server/share`

The directory is mounted manually using:

`sudo mount -t nfs 192.168.56.10:/srv/nfs/corp_server/share`

Persistent mounting is configured in:

`/etc/fstab`

The following entry is used:

`192.168.56.10:/srv/nfs/corp_server/shared /mnt/nfs/corp_server/share nfs defaults,_netdev 0 0`

The mount configuration is verified using:

`mount | grep nfs`

NFS is used as the file-sharing protocol.

The persistent configuration allows the clients to mount the shared directory automatically during system startup when the server is available.

![NFS Client1 Mount](screenshots/nfs_client1_mount.png)

## Tests
The following functional tests are performed:

- Create files from corp_server
- Create files from corp_client1
- Create files from corp_client2
- Move files from local storage to shared storage
- Modify shared files from different Linux clients
- Verify file accessibility across all three systems
- Verify consistent file permissions and ownership
- Verify that unauthorized users are denied access
- Verify persistent mounts after system reboots

## Security
The solution implements the following security mechanisms:

- Restricted NFS exports
- IP-based firewall restrictions
- TCP port 2049 limited to authorized clients
- SELinux in enforcing mode
- Group-based access control
- Consistent UID and GID values
- Access Control Lists (ACLs)

These measures follow the principle of least privilege and help prevent unauthorized access to corporate data.

## Limitations
The current solution does not include:

- High availability
- Centralized identity management
- Automated backups
- Disaster recovery
- Redundant storage

These mechanisms should be considered before deploying the solution in a production environment.

## Conclusion

The solution is designed to provide CorpIT with centralized, secure and reproducible internal file sharing for Linux systems.

NFS enables multiple clients to access the same centralized filesystem without relying on external cloud-based synchronization services.

Consistent user identities, group-based permissions and layered security mechanisms provide a foundation for reliable and maintainable file sharing.

Combined with Samba, the infrastructure supports cross-platform interoperability, reduces cloud dependency and improves IT sovereignty.

![NFS Filesharing](screenshots/nfs_file_sharing.png)
