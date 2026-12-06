## Pritunl Data Base Backup Restoration

**Since your current setup is now:**
```
•	Ubuntu 24.04 ✅
•	MongoDB 8.0.38 ✅
•	Pritunl 1.34.4822.59 ✅
```

**Identify your backup format**
```
pritunl/
 ├── users.bson
 ├── servers.bson
 ├── settings.bson
 └── ...
```

**MongoDB dump folder**
```
root@pritunl:~# cd /home/sharif/
root@pritunl:/home/sharif# ll
-rw-r--r-- 1 root   root   3212640 Dec  6 11:43 pritunl-2026-12-05.tar.gz
root@pritunl:/home/sharif# tar -xzvf pritunl-2026-12-05.tar.gz
```
```
/home/sharif/dump-2026-12-05/
/home/sharif/dump-2026-12-05/pritunl/
ls -lah /home/sharif/dump-2026-12-05/pritunl/
```

**Stop Pritunl**
```
sudo systemctl stop pritunl
```
**Keep MongoDB running:**
```
sudo systemctl status mongod
```

**Drop the empty Pritunl database**
```
mongosh
```
**Check databases:**
```
show dbs
```
**Drop current empty Pritunl database:**
```
use pritunl
db.dropDatabase()
```
**Then**
```
exit
```
**Restore your backup**
```
sudo mongorestore --db pritunl /home/sharif/dump-2026-12-05/pritunl/
```
**Restart services**
```
Start Pritunl
```
```
sudo systemctl restart mongod
sudo systemctl restart pritunl
```

**Check:**
```
sudo systemctl status mongod
sudo systemctl status pritunl
```
**Verify database restored**
```
use pritunl
show collections
```
**Run through default administrator credentials:**
**If the setup page asks for the setup key**
```
sudo pritunl setup-key
```
**Then get the default administrator credentials:**
```
sudo pritunl default-password
```
**Login:**
```
https://<SERVER-IP>:443
```
<img width="1067" height="928" alt="image" src="https://github.com/user-attachments/assets/164a30c8-bcae-428e-b42b-d63a25bebb39" />
<img width="1095" height="769" alt="image" src="https://github.com/user-attachments/assets/e47d2dfb-1f7e-4382-b92b-dc944df6a4c0" />


XXX…………………………..End…………………………XXX
