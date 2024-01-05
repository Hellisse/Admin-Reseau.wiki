Pour le TP5, on va utiliser l'ESXI 4102.

## Prérequis :
<details>
<summary>Prérequis</summary>
Il faut l'allumer et ouvrir la console, appuyer sur f2. Le mdp est `Password_123`.

Dans les options, aller dans "*Configure Managment network*" -> "*DNS configuration*". On change en manuel pour mettre pour changer le "*hostname*" en esx102.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8b90f151-bec0-4020-8ae9-472e75f9635b)

Ensuite aller dans IPV4 configuration pour mettre l'ip en statique en `172.31.201.110`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/cc1b5007-432c-4460-9663-655bead948ce)

On peut maintenant aller à son adresse via [https://172.31.201.110/](https://172.31.201.110/).
</details>

## Mise en réseau
<details>
<summary>Mise en réseau</summary>

Dans networking -> virtual switchs -> add standard virtual switch switch.

Comme nom du switch "VMs". Dans "*uplink*" choisir "*vmnic3*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/619084e4-8e22-448a-b196-26a24b12126d)

Re-ajouter un switch, nommé le "*SAN*" et dans "*uplink*", mettre le "*vmnic2*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f43ec946-50c5-44cf-857e-308d8bb0cedd)

Re-créer un dernier switch nommé "vMotion" et associer le au "vmnic1".


![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/57455e14-0554-4940-820c-eba46b359cbf)

Dans "*port groups" supprimer le "*VM Network*". Et créer un nouveau port group, nommé le "VMs", comme id 210 et comme vswitch sélectionner "*VMs*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f1577d64-edc6-4701-b397-c6dd4ca83e01)

Ajouter un nouveau port group, nommé "SAN", tjr id 210 et comme vswitch SAN

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/97a247ae-a3ba-4502-abb5-9416773551fd)

Et un dernier nommé "vMotion", id 210 et vswitch "vMotion"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6c0e83ac-58f7-469c-aa46-56ed5342dc41)

Dans "*VMkernel nics*", ajouter un vm kernel. Il sera sur le group de port "SAN". IP en static avec l'adresse `10.0.1.110` et le masque `255.255.255.0`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/efcb4658-49c1-4284-965a-9befa3343ed0)

Dans storage -> adapters -> software iSCSI. Cocher "enabled". Dans "*CHAP authentification*" mettez *Use CHAP* dans name mettez 10 et secret le mot de passe par défaut donc "*superIscsiSecret*".
Pour "*Mutual CHAP authentification*" mettez "*Use CHAP unless prohibited by target*". 
Dans "*Network port binding*", cliquez sur "*add port binding*" et sélectionnez le SAN. 
Dans "*Dynamic target*" ajoutez en une et introduisez l’IP ad-hoc donc `10.0.1.1`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8306c65a-baed-41bb-a46d-cc0f17db6c89)

Sur votre machine, dans "hosts" se trouvant `C:\Windows\System32\drivers\etc` ajoutez la ligne :
```
172.31.91.100 vcenter.ephec-ti.labo
```
Vous devriez normalement pouvoir accéder au lien suivant [https://vcenter.ephec-ti.labo/](https://vcenter.ephec-ti.labo/). 
Pour les identifiants, ce sont les mêmes que pour le proxmox.
</details>

## Dans le vCenter
<details>
<summary>Dans le vCenter</summary>

Allez dans "*datacenter*" -> "*labo*" et cliquez sur "*actions*" -> "*new cluster*". Nommez-le "*3TL2-1*", cochez "*vShpere DRS*" et "*vSphere HA*". Et créez le.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/74003f75-fbf7-4214-b38d-33e23f1b4d84)

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/5ade96c9-4c54-491b-8af3-d1496cf5c236)

Toujours dans "*actions*", cliquez sur "*add hosts*". Dans "*hostname*", mettez le nom de votre l'adresse IP de votre esx donc `172.31.201.110` et comme mot de passe + username ceux pour vous connecter à votre esx.

Et une deuxième avec les informations votre esx de d'habitude. 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c460b6e5-a601-4343-a2ec-7f5487a94372)

Avant d'activer le vmotion, on doit modifier les 2 esx.
Dans l'ancien esx -> networking -> VMkernel NICs -> supprimer le vm vmotion (normalemement le vmk1).

Dans le nouvel esx, aller dans networking -> port group et mettre tous les VLAN ID à 0 sauf celui du "VMs". Aller dans l'onglet "VMkernel NICs" et modifier l'adresse du SAN et la mettre en `10.0.1.121`.

Aller dans "Virtual Switch" (tjr dans le nouvel esx), modifier les paramètres du switch VMs et cocher tout "accept" dans "Security".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3728eeda-7995-44b0-879b-820bc465f818)

Sur vos 2 esx, vous devriez voir les 2 datastores dans "storage" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/67b97f59-849d-406c-9e87-18983f1db015)

On va maintenant activer le vmotion sur les vmkernel des 2 esx. 
Sélectionner l'un des 2 esx et aller dans "*configure*" -> "*networking*" -> "*vmkernel adapter*" et cliquez sur les 3 petits points à côté du vmkernel management network (normalement le vmk0).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a3669508-b1f6-414c-a5e8-7c13cf264272)

Chochez "*vMotion*" et cliquez sur "*Ok*", faites de même pour l'autre esx.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d8365ea7-af60-4016-bbf3-2dfc4f876595)

On va maintenant quitter le mode maintenance, faites un clique droit sur un esx -> "maintenance mode" -> "exit maintenance mode" et faites de même pour l'autre esx.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/76a9d318-b6b5-4606-8692-134507c9dd79)

Vérifiez que SSH est bien activé dans "*configure*" -> "*system*" sur les 2 esx.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f1b5820f-77a9-4ba4-a322-53d021f531e5)

On va maintenant, migrer une VM, faites un clique droit -> "migrate" 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/965fb00f-a13a-4c31-a0a9-6e37d08fd75c)

Laissez sélectionné "*Change computer resource only*", cliquez sur "*Next*". Sélectionnez le nouvel esx, cliquez sur "*Next*".
Pour le réseau, sélectionnez le seul disponible (VMs) et cliquez sur "*Finish*". La VM devrait être migrée.
</details>

