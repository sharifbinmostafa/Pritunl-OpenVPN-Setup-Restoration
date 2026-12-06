**Pritunl Installation guidelines**
##OpenVPN Authentication 
Newer OpenVPN clients may send the password in an encoded format. This format will not be recognized by the Pritunl server resulting in authentication errors. This issue has been fixed in an update and can be fixed by updating to the latest Pritunl package.##

**Ubuntu 24.04**
##Older versions of Ubuntu have encountered issues with outdated OpenVPN builds. The Pritunl repository provides continuous testing and updates only for RHEL distributions to ensure future support. Future support with Ubuntu installations is not tested or guaranteed.
Run the commands below to install Pritunl on any other provider with Ubuntu 24.04##

```
sudo tee /etc/apt/sources.list.d/mongodb-org.list << EOF 
deb [ signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse 
EOF 
```
```
sudo tee /etc/apt/sources.list.d/openvpn.list << EOF 
deb [ signed-by=/usr/share/keyrings/openvpn-repo.gpg ] https://build.openvpn.net/debian/openvpn/stable noble main 
EOF 
```
```
sudo tee /etc/apt/sources.list.d/pritunl.list << EOF 
deb [ signed-by=/usr/share/keyrings/pritunl.gpg ] https://repo.pritunl.com/stable/apt noble main 
EOF 
```
```
sudo apt --assume-yes install gnupg 
```
```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo 
gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor --yes 
curl -fsSL https://swupdate.openvpn.net/repos/repo-public.gpg | sudo 
gpg -o /usr/share/keyrings/openvpn-repo.gpg --dearmor --yes 
curl -fsSL https://raw.githubusercontent.com/pritunl/pgp/master/pritunl_repo_pub.asc 
| sudo gpg -o /usr/share/keyrings/pritunl.gpg --dearmor --yes 
```
```
sudo apt update 
```
```
sudo apt --assume-yes install pritunl openvpn mongodb-org wireguard wireguard-tools 
```
```
sudo ufw disable 
```
```
sudo systemctl start pritunl mongod 
sudo systemctl enable pritunl mongod
```
**Ubuntu version**
```
cat /etc/os-release
```
**CPU**
```
lscpu
```
**MongoDB version**
```
mongod --version
```
**MongoDB package**
```
apt list --installed | grep mongo
```
**Check MongoDB log**
```
sudo journalctl -u mongod -n 100 --no-pager
```
**Kernel messages**
```
dmesg | tail -50
```
**After MongoDB is fixed, check whether ports 80 or 443 are already occupied:**
```
sudo ss -tulpn | grep ':80'
sudo ss -tulpn | grep ':443'
```

**If another application is using 27017**
**If it isn't MongoDB, identify the application first before stopping it.**
```
sudo ss -tulpn | grep 27017
```

**If MongoDB crashes immediately**
```
sudo systemctl stop mongod
```
```
Mongod
```
**MongoDB version**
```
mongod --version
```
**it immediately returns**
```
Illegal instruction (core dumped)
```

**Kernel log confirms:**
```
traps: mongod trap invalid opcode
```

**Check whether MongoDB is already running**
```
ps -ef | grep mongod
```

**Then simply check:**
```
sudo systemctl status mongod
```
```
sudo kill -9 1234
sudo systemctl start mongod
```
**(replace 1234 with the actual PID).**


**If this is Proxmox - Set the VM CPU to:**
```
VM
└── Hardware
      └── Processors
            └── Edit
```
**CPU Type: kvm64 to host**
```
Reboot the VM.
```

**Then start the services:**
```
sudo systemctl restart mongod
sudo systemctl status mongod
sudo systemctl restart pritunl
```

**Check your MongoDB configuration**
```
cat /etc/mongod.conf
```

**Check whether the database path exists**
```
ls -ld /var/lib/mongodb
ls -la /var/lib/mongodb
```
**Check the log directory**
```
ls -ld /var/log/mongodb
ls -la /var/log/mongodb
```
**Verify ownership**
```
sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chown -R mongodb:mongodb /var/log/mongodb
```
**Retry**
```
sudo systemctl restart mongod
```
**Check for stale socket or PID files**
```
sudo find /tmp -name "mongodb*.sock"
sudo find /run -name "mongod.pid"
```

**If you find stale files while mongod is not running, remove them:**
```
sudo rm -f /tmp/mongodb-27017.sock
sudo rm -f /run/mongod.pid
```
**Then:**
```
sudo systemctl restart mongod
**Show the full startup error**
```
sudo -u mongodb mongod --config /etc/mongod.conf
```
**The root cause was the stale socket file:**
```
/tmp/mongodb-27017.sock
```
**After you removed it:**
```
sudo rm -f /tmp/mongodb-27017.sock
```
```
**MongoDB started successfully.**
**Now check Pritunl**
```
sudo systemctl restart pritunl
sudo systemctl status pritunl
```
**It should show:**
```
Active: active (running)
```
**Check if Pritunl can connect to MongoDB**
```
sudo journalctl -u pritunl -n 50 --no-pager
```
**Verify the web interface**
```
https://<SERVER-IP>:443
```
**If the setup page asks for the setup key**
```
sudo pritunl setup-key
```
**Then get the default administrator credentials:**
```
sudo pritunl default-password
```
**Example:**
```
Administrator Username:
admin
Administrator Password:
Xxxxxxxxxxxxxxxx
```
**Use these to log in after completing the initial setup.**
```
sudo systemctl status pritunl
```
```
sudo ss -tulpn | grep -E '80|443'
```
**Edit Pritunl configuration**
```
sudo nano /etc/pritunl.conf
```
**Change:**
```
"mongodb_uri": ""
```
**to:**
```
"mongodb_uri": "mongodb://127.0.0.1:27017/pritunl"
```
**Your file should look like:**
```
{
    "debug": false,
    "bind_addr": "0.0.0.0",
    "port": 443,
    "log_path": "/var/log/pritunl.log",
    "temp_path": "/tmp/pritunl_%r",
    "local_address_interface": "auto",
    "mongodb_uri": "mongodb://127.0.0.1:27017/pritunl"
}
```
**Then Save**
**Restart services**
```
sudo systemctl restart mongod
sudo systemctl restart pritunl
```
**Check** 
```
sudo systemctl status mongod
```
```
Active: active (running)
```
**Then Check**
```
sudo systemctl status pritunl
```
```
Active: active (running)
```
// **Use Pritunl credentials and Access it**

XXX…………………………..End…………………………XXX
