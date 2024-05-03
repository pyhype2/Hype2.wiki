# Quick Install

On Debian,

## 1- Create a bridge interface

Install the bridge package:
```
apt install bridge-utils
```


On your host, create the bridge interface br0, according to your network with :

int The existing physical interface (example : enp1s0)
ip your fixed IP netmask your netmask (example: 255.255.255.0)
gateway your gateway

```
auto br0
iface br0 inet static
bridge_ports
bridge_fd 0
bridge_maxwait 0
address
netmask
gateway

auto 
iface  inet manual
```
NB:You can also create the bridge in cli, please refer to : https://www.baeldung.com/linux/bridging-network-interfaces as example.

## 2 - Install git and clone the repo
```
apt install git
git clone https://github.com/pyhype2/Hype2.git
```
## 3 - Start the install script
```
cd Hype2
sh ./install.sh
```

## 4 - Start

```
python3 ./app.py
and go to https://your_ip/
```
```
Login: admin@admin.com
Pass:  admin
```