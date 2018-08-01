As we don't have a downloadable image or an easy way to install the software this page contains rough and ready instructions that start with a new raspberry pi zero to produce a working image.

### Getting a raspberry pi on of the home Wifi
1. Copy the latest raspbian stretch lite image to an sd card using your favorite tool.
2. To get the raspberry pi on your home network mount the SD card on a linux desktop and create a file here /etc/wpa_supplicant/wpa_supplicant.conf
wpa_passphrase "Your SSID" "Your Passphrase"
to produce a pre shared key
country=GB
network={
        ssid="Your SSID"
        #psk="Your Passphrase"
        psk=e6c81670b7b6d09d51c7d882127243d19e9cf01de7c0aa7086e6592a1970e75a
}
3. Enable ssh - either by booting the pi and using a keyboard use raspi-config -> interfacing options - or create a file called 'ssh' in the boot partition

### Building the DHT reading software
* Copy over the DHT folder (dht11.c and dht.sh)
* Configure the connected sensors in dht.sh - see [SensorConfig]
* Install wiring pi (sudo apt-get install wiringpi)
* build dht11 (gcc -o dht11 dht11.c -lwiringPi)
* Install the service
* * Copy dht.sh (from initd.dht.sh) to /etc/init.d (and make it and dht.sh in /home/pi/dht executable)
* * enable the server using (sudo systemctl enable dht.sh) from /etc/init.d  [Can start with "sudo service dht start" or reboot]
* * make sure that /var/log/dht.log is writable by pi user

### To get the front end running
* Copy over the sensorServer source files to ~/SensorServer
* Install all the node js dependencies
* * Install nodejs, nodemon
* * Download from https://nodejs.org/dist/v10.0.0/node-v10.0.0-linux-armv6l.tar.xz unpack and copy all to /usr/local  (sudo cp * /usr/local/ -r) 
* * sudo npm install -g nodemon
* * npm install ioctl
* * sudo apt-get install libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev build-essential g++ (some of these are already installed)
* * npm install canvas
* * npm install socket.io
* To write to the OLED display - need to add i2c support to the rasppi
* * sudo raspi-config and enable i2c 
* Install as service
* * Copy _sensorServer.sh to /etc/init.d/sensorServer (make executable)
* * Copy sensorServer.sh to ~/SensorServer (make execuatable)
* * "sudo systemctl enable sensorServer.sh" and reboot
* * touch' the sensorServer.log file in .var/log and make it user owned