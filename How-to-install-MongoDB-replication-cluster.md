# Prepare VM
1. Create instance 1 unit (Ubuntu 18.04 TLS)
2. Allow firewall for access
3. add second disk 500GB

Command: check disk

```bash
lsblk
```
# Pre-install MongoDB
### Import the public key used by the package management system
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add –
```