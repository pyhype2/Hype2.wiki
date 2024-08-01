# Installer les exigences

Pour votre sécurité, vous pouvez également trouver les paquets sur pip ou pipx et l'exigence. Fichier txt.

## Mettre à jour et installer les paquets

```sh
apt-get update -y -qq
apt-get install git lxc lxcfs lxc-templates qemu qemu-utils qemu-kvm virtinst bridge-utils virt-manager libvirt-daemon libvirt-daemon-system virt-viewer libvirt-clients libosinfo-bin websockify sqlite3 novnc ovmf swtpm swtpm-tools -y
apt-get install python3 python3-flask python3-flask-login python3-flask-sqlalchemy python3-requests python3-lxc python3-libvirt python3-psutil python3-werkzeug python3-websockify python3-novnc python3-flask-socketio python3-openssl
apt-get install openvswitch-switch openvswitch-common

```
## Cloner le dépôt

```sh
git clone https://github.com/pyhype2/Hype2.git
cd Hype2
```
## Configurer Libvirt pour démarrer au démarrage

```sh
systemctl --quiet enable --now libvirtd
systemctl --quiet  start libvirtd
```
## Créer un réseau de ponts

Ce pont vous permettra de connecter vos serveurs et conteneurs virtuels à votre réseau local afin d'y accéder facilement.

```sh
cp ./bridged.xml /usr/share/libvirt/networks/
virsh net-define bridged.xml
virsh net-start bridged
virsh net-autostart bridged
```

Sur votre hôte, créez l'interface de pont "br0", selon votre réseau avec :
- **int** L'interface physique (exemple : enp1s0)
- **ip** votre IP fixe
- **netmask** votre netmask (exemple: 255.255.255.0)
- ** passerelle** votre passerelle

```sh
auto br0
iface br0 inet static
bridge_ports <int>
bridge_fd 0
bridge_maxwait 0
address <ip>
netmask <netmask>
gateway <gateway>
```
## Modifier Configuration de Qemu

Cela permettra à Qemu de fonctionner comme root et d'activer VNC sur toutes les adresses de la console.

# Base de données pour les utilisateurs

Une base de données par défaut est fournie dans le git (install/db.db.admin_exemple), l'utilisateur par défaut est admin@admin.com / admin.
Pour utiliser cette base de données, il suffit de changer le nom de db.db.admin_exemple à db.db

Une fois connecté, vous pourrez créer/gérer des utilisateurs directement sur le logiciel.

```sh
cp db.db.admin_example db.db
```

Pour des raisons de sécurité, vous devez supprimer **db.db.admin_example**





