The way the sensor data is synchronized between client and server is simply using an NFS share - by convention if the DHT software finds a valid mount point called server it will copy all its sensor data there.

### On the Pi acting as the sever
Create a soft link from /srv/dht to /home/pi/dht/local (so the local readings and remote readings are written to the same place)

sudo ln -s /home/pi/dht/local/ /srv/dht
Install nfs server 
apt-get install nfs-kernel-server nfs-common (Only nfs-kernel-server should be required)
Export /srv/dht + host info (add that to /etc/exports) ready for writing the other Pi's files

### On the client 
use auto mount - add a auto.sensors containing "dht 192.168.1.121:/srv/dht"