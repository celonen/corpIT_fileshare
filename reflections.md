# Reflections - Fileshare CorpIT

## Planning
The goal of this lab is to create an internal, reproducible file-sharing solution that reduces the company's reliance on external cloud services. 

## Technology Selection
- NFS for Linuxbased clients. 
- Samba and SMB for Windows- and macOS-clients.
- Vagrant for reproducible provisioning of virtual machines.
- Ansible for Automated Configuration Management.
- Git for version control and traceability.

## Security Considerations
I have chosen to keep SELinux in Enforcing mode and restrict network access using firewalld. User permissions are managed through individual accounts and shared groups.

## Challenges and Troubleshooting
Doccumented on an ongoing basis.

- <b>Background:</b> Originally my filesharing solution included a section on how to create 3 VM:s automatically with Vagrant software. 
- <b>Problem:</b> Incomplete Vagrant installation and network connection errors. 
- <b>Cause:</b> Vagrant got "Timed out while waiting for the machine to boot" error messages and was unable to connect to the network or communicate with the guest machine within the configured time period.
- <b>Action:</b> Increased the booting time period, memory and cpus. Debugged Vagrant, added GUI and reinstalled the software. 
- <b>Result:</b> Unchanged and because Vagrant was a bonus feature and not mandatory to complete the project (I still created 3 VM:s manually), I removed the section. 

![Vagrant_debug_msg](screenshots/vagrant_debug.PNG)

![Vagrant_code](screenshots/vagrant_up_error_code.PNG)

- <b>Background:</b> Originally my filesharing solution also included how to create scripts with Ansible that had automated the configuration and cloning process of the 3 VM:s.
- <b>Problem:</b> Approaching project deadline and incompleted Vagrant software installation.
- <b>Cause:</b> Vagrant's failed installation and network connection error. 
- <b>Action:</b> Vagrant was needed for Ansible to work, without Vagrant there was no point in implementing Ansible.
- <b>Result:</b> Because Vagrant was a bonus feature and not mandatory to complete the project (I still created 3 VM:s manually), I removed this section from the solution.

Overall, I learned the importance of systematic troubleshooting by verifying network connectivity, service status, firewall rules, configuration files, authentication, permissions and system logs before testing client access.

Identifying the root cause is more effective than making random configuration changes or disabling security mechanisms.

## Lessons Learned
Documented after each completed task.

### 1. NFS (Network File System)

- <b>Centralized storage:</b> I learned how multiple Linux clients can access the same filesystem directly without relying on local copies or cloud synchronization.

- <b>Permissions:</b> Consistent UID and GID values are essential when using AUTH_SYS. ACL and SGID help maintain shared permissions and group ownership.

- <b>Security:</b> Restricted exports and firewall rules reduce unauthorized access.

### 2. Samba (SMB)

- <b>Interoperability:</b> Samba enables Windows clients to access Linux-based storage through the SMB protocol.

- <b>Authentication:</b> Linux system accounts and Samba's local user database must be configured correctly.

- <b>Access control:</b> Samba configuration, Linux permissions, and firewall rules must work together.

- <b>Security:</b> SMB3 encryption, authenticated access and disabled guest access improve security.

- <b>Troubleshooting:</b> `testparm` and `smbstatus` are valuable tools for configuration validation and troubleshooting.

### 3. Combining NFS and Samba
I learned how NFS and Samba can provide cross-platform access to the same underlying filesystem.

Consistent permissions, user identities and group ownership are essential to ensure interoperability. Differences in file locking and caching must also be considered when multiple clients modify shared files concurrently.

## Future Improvement
- Centralized identity management using Kerberos or LDAP.
- Backup and recovery.
- Disk monitoring and surveillance.
- Encrypted NFS communication.
- Redundancy and high availability. 

## Conclusion
This project strengthened my understanding of Linux administration, network storage, authentication, access control and cross-platform interoperability.

My main takeaway is that a file-sharing solution must not only be functional but also secure, reliable, maintainable and scalable.

Combining NFS and Samba provides a practical foundation for reducing cloud dependency, improving IT sovereignty and maintaining greater control over corporate data.
