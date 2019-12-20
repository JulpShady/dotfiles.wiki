[Préparation des partitions avec parted]

je vais donc chiffrer très rapidement [DEVICE]: 

`cryptsetup -v -y luksFormat /dev/[DEVICE]`

Confirmer en tapant YES (en majuscules).

Ensuite entrer une "phrase de chiffrement" 2 fois. !!! A CONSERVER !!! 

Chiffrer en SHA1.


Choisir le "label" du "conteneur" que l'on "mappera" par la suite : je le nommerais Arch

`cryptsetup luksOpen /dev/[DEVICE] Arch`



Installation de lvm2 après celle de LUKS (attention à bien mettre /dev/mapper/sda2, sinon lvm2 prends la "place" de luks)

Code : Tout sélectionner

`pvcreate /dev/mapper/sda2 
vgcreate vg0 /dev/mapper/sda2`

Création puis activation des partitions

`lvcreate -C y -L 8G -n swap vg0
lvcreate -C y -L 64G -n root vg0
lvcreate -C y -l 100%FREE -n home vg0
vgchange -ay`
