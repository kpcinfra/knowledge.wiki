# Prepare VM
1. Create instance 1 unit (Ubuntu 18.04 TLS): mongodb-1
2. Allow firewall for access
3. Add second disk 500GB

# Pre-install MongoDB
### Import the public key used by the package management system
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```

### Create a list file for MongoDB
```bash
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```

### Mount secondary disk to MongoDB data directory
```bash
lsblk
sudo file -s /dev/sdb
sudo mkfs -t xfs /dev/sdb
sudo mkdir -p /var/lib/mongodb
echo "/dev/sdb /var/lib/mongodb  xfs defaults,noatime  0 0" | sudo tee -a /etc/fstab
sudo mount -a
```

### Sync time by NTP
```bash
sudo apt-get update -y
sudo apt install ntp
sudo systemctl enable ntp
sudo systemctl start ntp
```

## Optimization
### Turn off “Core dump”
```bash
sudo sed -i 's/enabled=1/enabled=0/g' /etc/default/apport
```

### Increase OS Limits
```bash
sudo nano /etc/security/limits.conf
```
Add line in below
```bash
soft nofile 64000
hard nofile 64000
soft nproc 32000
hard nproc 32000
```

### Disable Transparent Huge Pages
```bash
#sudo apt install sysfsutils
#echo "kernel/mm/transparent_hugepage/enabled = never" | sudo tee -a /etc/sysfs.conf
#echo "kernel/mm/transparent_hugepage/defrag = never" | sudo tee -a /etc/sysfs.conf
```
Reboot your machine

# Installation MongoDB
### Update and Install software
```bash
sudo apt update -y
sudo apt install -y mongodb-org
```

### Change owner for MongoDB data directory
```bash
sudo chown mongodb:mongodb -R /var/lib/mongodb
```

### Enable & Start mongod service
```bash
sudo systemctl enable mongod
sudo systemctl start mongod
```

# Configuration
### Edit file
```bash
sudo nano /etc/hosts
```

Example hosts file: MongoDB hosts
```bash
172.31.26.40 mongodb-1
172.31.24.34 mongodb-2
172.31.20.224 mongodb-3
```

### Generate keyfile for internal authentication
```bash
sudo mkdir -p /etc/mongodb
sudo openssl rand -base64 512 > /etc/mongodb/keyfile
sudo chown mongodb:mongodb -R /etc/mongodb
sudo chmod 400 /etc/mongodb/keyfile
```

### Edit mongodb configuration file
```bash
sudo nano /etc/mongod.conf
```
Config in below
```bash
# ...snipped...
# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0

security:
  keyFile: "/etc/mongodb/keyfile"
  authorization: "enabled"

replication:
  replSetName: "rs0"
# ...snipped...
```

### Restart service
```bash
sudo systemctl restart mongod
```

# Create new instance: mongodb-2
1. Snapshot mongodb-1
2. Create instance by snapshot of mongodb-1
3. Add second disk 500GB

Remark: SSH can't running

Go to instance and checkbox
- Enable connecting to serial ports
- Turn on display device
and connect to serial console port 1 (console)

### Mount secondary disk to MongoDB data directory
```bash
lsblk
sudo file -s /dev/sdb
sudo mkfs -t xfs /dev/sdb
sudo mkdir -p /var/lib/mongodb
echo "/dev/sdb /var/lib/mongodb  xfs defaults,noatime  0 0" | sudo tee -a /etc/fstab
sudo mount -a
```

### Change owner for MongoDB data directory
```bash
sudo chown mongodb:mongodb -R /var/lib/mongodb
sudo chown mongodb:mongodb -R /etc/mongodb
sudo chmod 400 /etc/mongodb/keyfile
```

### Enable & Start mongod service
```bash
sudo systemctl enable mongod
sudo systemctl start mongod
```

# Switch to mongodb-1
Test with Telnet
```bash
telnet ip_mongo-2 27017
mongo
```

### Initial Replica Set
```bash
rs.initiate({
   _id : "rs0",
   members: [ { _id : 0, host : "your_ipaddress_mongodb-1:27017" } ]
})
```

### Authentication
```bash
use admin
db.createUser(
  {
    user: "admin",
    pwd: "your_password",
    roles: [ { role: "root", db: "admin" } ]
  }
)
```

```bash
db.createUser(
  {
    user: "user1",
    pwd: "your_password",
    roles: [ { role: "readWrite", db: "example-db" } ]
  }
)
```

### Add member
```bash
mongo -u admin
```
```bash
rs.add("ipaddress_mongo-2:27017")
rs.addArb("ipaddress_mongo-arbiter:27017")
```

# Create new instance: mongodb-arbiter
1. Create instance 1 unit (Ubuntu 18.04 TLS): mongodb-arbiter
### Import the public key used by the package management system
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```

### Create a list file for MongoDB
```bash
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```

### Sync time by NTP
```bash
sudo apt-get update -y
sudo apt install ntp
sudo systemctl enable ntp
sudo systemctl start ntp
```

## Optimization
### Turn off “Core dump”
```bash
sudo sed -i 's/enabled=1/enabled=0/g' /etc/default/apport
```

### Increase OS Limits
```bash
sudo nano /etc/security/limits.conf
```
Add line in below
```bash
soft nofile 64000
hard nofile 64000
soft nproc 32000
hard nproc 32000
```

### Disable Transparent Huge Pages
```bash
#sudo apt install sysfsutils
#echo "kernel/mm/transparent_hugepage/enabled = never" | sudo tee -a /etc/sysfs.conf
#echo "kernel/mm/transparent_hugepage/defrag = never" | sudo tee -a /etc/sysfs.conf
```
Reboot your machine

# Installation MongoDB
### Update and Install software
```bash
sudo apt update -y
sudo apt install -y mongodb-org
```

### Change owner for MongoDB data directory
```bash
sudo chown mongodb:mongodb -R /var/lib/mongodb
```

### Enable & Start mongod service
```bash
sudo systemctl enable mongod
sudo systemctl start mongod
```

# Configuration
### Edit file
```bash
sudo nano /etc/hosts
```

Example hosts file: MongoDB hosts
```bash
172.31.26.40 mongodb-1
172.31.24.34 mongodb-2
172.31.20.224 mongodb-3
```

### Generate keyfile for internal authentication
```bash
sudo mkdir -p /etc/mongodb
sudo openssl rand -base64 512 > /etc/mongodb/keyfile
sudo chown mongodb:mongodb -R /etc/mongodb
sudo chmod 400 /etc/mongodb/keyfile
```

### Edit keyfile configuration file
Copy all config from mongodb-1
```bash
sudo nano /etc/mongodb/keyfile
```

### Edit mongodb configuration file
Copy all config from mongodb-1
```bash
sudo nano /etc/mongod.conf
```

Copy keyfile from mongodb-1


### Restart service
```bash
sudo systemctl restart mongod
```

### Go to mongodb-arbiter
Test with Telnet
```bash
telnet ip_mongo-arbiter 27017
```

### Add member
```bash
mongo -u admin
rs.addArb("ipaddress_mongo-arbiter:27017")
```
