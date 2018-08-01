The list of sensors is configured by supplying arguments in the bash script that starts the software

So in ~/pi/dht/dht.sh

./dht11 -n "Living Room" -p 2 -t DHT11 -n "Kitchen" -p 0 -t DHT22 -s sever&

The above will configure two sensors

| Name  | Type  | Pin  |
|---|---|---|
| Living Room | DHT11  | 2  |
|  Kitchen | DHT22  | 0  |
