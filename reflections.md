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

- Problem: 
- Cause:
- Action:
- Result:

## Lessons Learned
Documented after each completed task.

## Opportunities for Improvement
- Centralized identity management using Kerberos or LDAP.
- Backup and recovery.
- Disk monitoring and surveillance.
- Encrypted NFS communication.
- Redundancy and high availability. 
