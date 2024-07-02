Vous trouverez ici quelques erreurs et solutions.

Ces erreurs peuvent apparaitres dans des cas spécifiques, par exemple si vous abandonnez une installation ou si vous supprimez un disque avant de détruire le serveur, si le hôte n'a plus d'épace disque... etc.

Les Solutions doivent, la plupart du temps, être saisies sur la CLI hôte (lignes de commande)

ERROR: Error destroying Requested operation is not valid: cannot undefine domain with nvram :

SOLUTION (on CLI): virsh undefine --nvram VM_NAME

⚠️ Détuit la VM

ERROR: Error stopping NOM_VM:Requested operation is not valid: domain is not running

SOLUTION 1 (on CLI): virsh reset VM_NAME

SOLUTION 2 (on CLI): virsh destroy VM_NAME (destroy the VM)

⚠️ SOLUTION 2 Will Détuit la VM

ERROR: libvirt: Storage Driver error : Requested operation is not valid: storage pool '' is not active

SOLUTION (on CLI in the Hype² folder): python3 -c "import app; pool = conn.storagePoolLookupByName('') pool.undefine()"

Supprimera du Pool mais le recréra si il reste utilisé
