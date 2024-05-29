# Quick Install

Sur  Debian,

## 1- Créer une interface de pont

Installer les paquets pour le pont :
```
apt install bridge-utils
```

Sur votre host, crée l'interface de pont br0, selon votre réseau avec ici :


int votre interface physique (par exemple : enp1s0)
ip votre IP fixe, netmask votre netmask (exemple: 255.255.255.0)
gateway votre gateway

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
NB: Vous pouvez aussi créer cette interface en ligne de commande voir (en anglais) : https://www.baeldung.com/linux/bridging-network-interfaces as exemple.

## 2 - Installer git et cloner the répertoire
```
apt install git
git clone https://github.com/pyhype2/Hype2.git
```
## 3 - Lancer le script d'installation
```
cd Hype2
sh ./install.sh
```

## 4 - Démarrer

```
python3 ./app.py
and go to https://your_ip/
```
```
Login: admin@admin.com
Pass:  admin
```