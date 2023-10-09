## Avant de commencer
<details>
<summary>Pour commencer notre infrastructure, il nous faut tout d'abord trois composantes :</summary>

* [Télécharger l'outil VM (Virtual Machine) Workstation](https://www.vmware.com/fr/products/workstation-pro/workstation-pro-evaluation.html)

* [Télécharger un hyperviseur ESXi VM Ware](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi8)

* [Télécharger CentOS 7 ISO](https://ftp.belnet.be/mirrors/CentOS/7/isos/x86_64/)
</details>


## Configurer le superviseur sur VMware
<details>
<summary>Configurer le superviseur sur VMware :</summary>


Une fois les contenus téléchargé, vous pouvez lancer VMWare (installez le si se n'est pas déjà fait) et allez dans l'onglet "File" pour créer une nouvelle machine virtuelle.

Activé l'installation custom et sélectionnez la dernière compatibilité du hardware en **ESXI**.

![Image1](https://github.com/Hellisse/Admin-Reseau/assets/92528653/f2fb4804-651b-4b97-9154-3920494896d8)


***

Suite à la selection, il vous sera demandé dans la page qui suit de sélectionnez une configuration. Nous allons donc ici prendre la deuxième option pour pouvoir intégré l'ISO VMVisor.

Vous pouvez passez les prochaines interfaces jusqu'à arriver à celle demandant le nombre de processus et ces coeurs. Leurs nombres peuvent être choisi en fonction de vos circonstances mais pour ce tuto, nous utiliserons un processeur avec 2 coeurs.

![Image2](https://github.com/Hellisse/Admin-Reseau/assets/92528653/7a78e8d8-452d-4bae-ad60-a536f1a65177)


***

Les autres interfaces peuvent être passer avec un rapide point d'arrêt sur la quantité de mémoire où resterons ici sur du 4 GO de RAM ainsi que l'espace alloué pour le stockage avec 140 GO de place.

Finalisez l'installation une fois que tous cela est fait.
</details>

## Configurer la machine ESXI
<details>
<summary>Configurer la machine ESXI :</summary>


![Image3](https://github.com/Hellisse/Admin-Reseau/assets/92528653/029b5752-1804-4f23-8e53-976057d6e7a0)

Lancez la machine virtuelle, vous devriez arrivé sur l'interface ci-dessus.

Acceptez les termes suivant jusqu'à arriver à la page d'initialisation du "_ROOT password_" (mot de passe du racine). Choisissez le mot de passe de votre choix, mais gardez en tête que les caractères rentrez ne sont pas forcément les caractères décris sur votre clavier. Dans note cas, nous prendrons le mot de passe **password_123**.

![Image4](https://github.com/Hellisse/Admin-Reseau/assets/92528653/44c4e830-ad4a-4331-8d75-93ccc9ab515f)

Après votre choix de mot de passe, un reboot de l'installation sera nécessaire (il le vous sera demandez dans les interfaces suivantes). Vous devriez arrivez à une page de hosting après ca finalisation.

![Image5](https://github.com/Hellisse/Admin-Reseau/assets/92528653/b6a2682c-05e5-4686-a868-e1d182a6a837)

Nous allons appuyez sur `f2` afin d'avoir accès au informations de l'hyperviseur. Connectez vous avez comme utilisateur *root* t mot de passe *Password_123*.
![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/2f494e03-75c4-4fd5-94d2-68da58f963d5)

Une fois sur le panel, rendez-vous dans "Configure Management Network" ensuite "IPV4 configuration"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/5f96a21f-b2ec-4df0-97a0-94c6823aa7c5)

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/500f949d-2b8a-463f-8114-1113ad4bd162)


Et notez l'adresse IP que vous voyez pour "Default Gateway" on en aura besoin plus tard.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b3464b1c-9f84-4597-9895-5b7dac1c6ce2)
</details>


## Accéder au panel de l'hyperviseur :
<details>
<summary>Accéder au panel de l'hyperviseur :</summary>

Une adresse vous est normalement donnée sur la page du hosting, vous pouvez vous connectez à l'IP en question.

Il se peut qu'une page vous confirmant que ce site est dangereux apparaissent, sélectionnez les paramètres avancés puis cliquez sur l'option pour accéder au site.

Par la suite, vous devriez arrivé sur une page vous demandant le mot de passe initialisez sur l'interface du root (le fameux _Password_123_) ainsi qu'un pseudo d'utilisateur.

* User name : root
* Password : Password_123

![Image6](https://github.com/Hellisse/Admin-Reseau/assets/92528653/7be4e5a3-7a9b-4975-80f3-9c620dc627bc)
</details>


## Ajouter un espace de stockage :
<details>
<summary>Ajouter un espace de stockage :</summary>


Il reste une dernière chose à faire sur VMWare, il vous est demandé de d'abord fermer la machine virtuelle.

Nous allons maintenant, rajoutez de l'espace de stockage pour les futures machines virtuelles, rendez-vous dans l'onglet VM est sélectionnez "settings".

![Image7](https://github.com/Hellisse/Admin-Reseau/assets/92528653/75ad60bb-d1df-4d2f-b687-1521cf4020c2)

Vous pouvez ensuite sélectionner "Add" comme sur le screenshot ci-dessous.

![Image8](https://github.com/Hellisse/Admin-Reseau/assets/92528653/88362ae5-40d2-48ee-9703-aad612d261c2)

Cliquez sur "Hard disk" et sur "next" par la suite. Vous devriez atteindre un panel vous demandant un type de disque (Normalement **Select a disk type**) dont vous ne devez pas changer, laisser le sur _SCSI_.

1. Dans ce nouveau panel "Select Disk", laissez l'option "Create a new virtual disk" et cliquez sur "next".

2. Dans le panel « Specify Disk Capacity », sélectionnez 60 GB et sélectionnez "Split virtual disk into multiple files".

3. Vous pouvez passer les prochains panels et finir la configuration.

![Image9](https://github.com/Hellisse/Admin-Reseau/assets/92528653/5dbcdee0-d8e3-4e06-abf0-d1755b53017a)

On peut maintenant redémarrer la machine virtuelle et se rendre sur le panel principal du site. La première étape avant d'installez les machines virtuelle **Centos-7** est de créer un disque de stockage.

1. Cliquez sur l'onglet storage.

![Image10](https://github.com/Hellisse/Admin-Reseau/assets/92528653/876e1375-7b0d-492e-bf84-a2cae2e188be)

2. Cliquez sur "new datastore".

![Image11](https://github.com/Hellisse/Admin-Reseau/assets/92528653/24dc8cb9-018d-459d-9ebf-e404d125e898)

3. Cela devrait vous diriger vers un panel "Select creation type" où vous devriez simplement cliquez sur "next". Nous allons, pour le nom, le nommer "datastore-60". Tapez next par la suite.

![Image12](https://github.com/Hellisse/Admin-Reseau/assets/92528653/e4ef6096-f128-47bc-a9d2-67a2a36b14aa)

4. Dans le panel "Select partitioning options" cliquez sur "next" et ensuite sur "Finish".

Nous pouvons désormais créer nos machines virtuelles.
</details>


## Créer les machines virtuelles :
<details>
<summary>Créer les machines virtuelles :</summary>
Ouvrez l'onglet "Virtual machines" et cliquez sur "create/register"

![Image13](https://github.com/Hellisse/Admin-Reseau/assets/92528653/ba874aac-8fce-4fea-a1e6-e80a7832d64f)

![Image14](https://github.com/Hellisse/Admin-Reseau/assets/92528653/e2defbec-2b7e-455d-a04b-52b4a452e031)




"Create a new virtual machine" puis appuyez sur "next".

* Pour le nom, nous mettrons "Centos-clients".
* Nous ne changeons rien dans "Compatability".
* Sélectionnez Linux dans "Guest OS family".
* Sélectionnez CentOS 7 (64-bits) pour "Guest OS version".

![Image15](https://github.com/Hellisse/Admin-Reseau/assets/92528653/629f5f3e-f275-4607-972e-f7cab9c18f5d)

Continuez sur "next".

***

Dans "Select storage", sélectionnez le nouveau stockage créer antérieurement (le "datastore-60").

![Image16](https://github.com/Hellisse/Admin-Reseau/assets/92528653/3a6917ed-b2dc-4397-bca3-0395ceb3504d)

Nous n'allons touché à rien dans le panel "Customize settings", juste cliquez sur "next" et ensuite finalisez en appuyant sur "finish".

***

Répétez la même procedure pour la seconde machine virtuelle avec pour seul différence son nom, vous l'appellerez ici "Centos-serveur".

![Image17](https://github.com/Hellisse/Admin-Reseau/assets/92528653/df3c3901-2364-4a8d-8810-434edd5c5f6c)
</details>

## Configuration du  et du réseau :
<details>
<summary>Configuration du vswitch et du réseau :</summary>


Configurons maintenant le **vswitch** pour le réseau.

Rendez-vous dans l'onglet "networking". Faites ensuite un clique droit sur ce même onglet et sélectionnez "Add port group".

![Image18](https://github.com/Hellisse/Admin-Reseau/assets/92528653/8834e1d5-edef-4ab1-bfd6-cb44dcc4a123)

![Image19](https://github.com/Hellisse/Admin-Reseau/assets/92528653/f5a77cdd-7596-416d-a16a-b60ed202cc23)

Nous allons ajoutez deux groupes, le premier s'appellera VLAN10 et le second VLAN20.

![Image20](https://github.com/Hellisse/Admin-Reseau/assets/92528653/43b8362d-1105-472a-b25c-2423c6d66bf8)

On va maintenant créer une nouvelle machine virtuelle qui servira de routeur. Les étapes sont les mêmes que les précédentes à la différence que nous l’appellerons « router ».

***

On va maintenant déplacer le port client dans le VLAN10 qui sera le port client. Dans l'onglet "virtual machines", cliquez sur la machine client "Centos-client" puis sur "Edit".

![Image21](https://github.com/Hellisse/Admin-Reseau/assets/92528653/e998efc2-21a9-46ee-8322-00a9770c2da4)

![Image22](https://github.com/Hellisse/Admin-Reseau/assets/92528653/e26c9b8f-ec1c-4b6a-b435-2a2301f2cc4e)

Scrollez jusqu’à "Network Adapter 1", la valeur par défaut devrait être "VM Network" changez la en "VLAN10". Et cliquez sur "Save".

![Image23](https://github.com/Hellisse/Admin-Reseau/assets/92528653/619c0976-d9b9-4e86-9095-b5feb5c9024a)

On va faire la même chose pour le « Centos-Serveur », mais cette fois le mettre dans le « VLAN20 ».

***

Nous devons maintenant, rajoutez le router dans les 2 groupes. L'opération ne change pas pour le premier VLAN (le 10 ici).

![Image24](https://github.com/Hellisse/Admin-Reseau/assets/92528653/5ccfdabe-e3e5-4abb-9765-bc4950f02ead)

Néanmoins, il est nécessaire pour le deuxième d’ajouter un nouveau _network adapter_ qu’on configura sur le VLAN20.

![Image25](https://github.com/Hellisse/Admin-Reseau/assets/92528653/6143310a-d337-4556-b1f0-fe552cf61ee0)

Il faudra par la suite en ajouter un troisième avec comme valeur **VM Network**.
</details>

## Ajouter les OS aux VM :
<details>
<summary>Ajouter les OS aux VM :</summary>


Pour continuer, nous allons désormais, rajoutez les OS à chaque VM. Rendez-vous sur la page d'édition de la VM et scrollez jusqu'à trouver l'option _CD/DVD Drive 1_. 

![Image26](https://github.com/Hellisse/Admin-Reseau/assets/92528653/6e0d81e8-420b-4571-862f-889062dfd4ad)

1. Changer "Host Device" par "Datastore ISO file" et cochez "Connect at power on".
2. Cliquez ensuite sur "Browse".
3. Dans ce nouveau menu, cliquez tout en sélectionnant « datastore-60 » l'option "upload". Sélectionnez dans votre explorateur de fichier votre fichier ISO de Centos-7.

![Image27](https://github.com/Hellisse/Admin-Reseau/assets/92528653/c647ac99-e76d-48cb-a789-9ec48c7ef64d)

![Image28](https://github.com/Hellisse/Admin-Reseau/assets/92528653/3d72b71c-9fd5-4a62-b252-0acca44639e2)

Sélectionnez le disque en question, vous devriez avoir ceci par la suite.

![Image29](https://github.com/Hellisse/Admin-Reseau/assets/92528653/47906eda-0c55-4b9b-8602-ec730161a585)
</details>


## Configuration  OS :
<details>
<summary>Configuration des OS :</summary>


Nous pouvons lancer la machine et cliquez sur la fenêtre du centOS.

![Image30](https://github.com/Hellisse/Admin-Reseau/assets/92528653/a30dbf22-b726-435e-8750-98754cc83b2c)

![Image31](https://github.com/Hellisse/Admin-Reseau/assets/92528653/cb8c8733-0a27-4e45-9d59-2363c47d1963)

Une fois la machine démarrée et après un peu de temps, un menu de choix devrait se présenter à vous. Sélectionner avec les flèches du clavier « install Centos 7 » et appuyez sur « Enter ».

![Image32](https://github.com/Hellisse/Admin-Reseau/assets/92528653/73b4e4a0-6f2f-4cce-aab3-cda32a6b075a)

Vous devrez attendre un petit moment avant que cette fenêtre s'affiche.

![Image33](https://github.com/Hellisse/Admin-Reseau/assets/92528653/78c7294b-479d-412a-8192-b713e5c9cd71)

Choisissez la langue que vous préférez, nous allons dans notre cas prendre "français belgique".
Ensuite, il faut aller dans "Nom d'hôte et réseau" et activer Ethernet. Cliquez ensuite sur "Terminé"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b0fa8ddc-6275-4dac-9cff-617f895b0aec)


***

Après cela, vous sélectionnerez "Destination d'installation" sur le menu qui suit. Terminez l'installation juste après la sélection.

![Image34](https://github.com/Hellisse/Admin-Reseau/assets/92528653/38727bbd-01b2-43ff-abd6-e171357e06f8)

En attendant que tous cela s'installe, allez sur "Mot de passe administrateur".

![Image35](https://github.com/Hellisse/Admin-Reseau/assets/92528653/d7eb7857-f18e-43a9-894e-a02cb2308891)

Définissez le même mot de passe que d'habitude (pour nous _Password_123_) et cliquez ensuite sur "terminé".

Maintenant, sélectionnez la création d'utilisateur,

![Image36](https://github.com/Hellisse/Admin-Reseau/assets/92528653/2ad5e343-af28-4241-b94e-363987d51dbf)

Comme c’est le client, nous mettrons "client" pour "nom et prénom" ainsi que le "nom d’utilisateur". Pour le mot de passe, restons sur du "Password_123".

![Image37](https://github.com/Hellisse/Admin-Reseau/assets/92528653/ae48268c-1870-4b58-9ef8-fd1c36df99fd)

Cliquez sur terminé, et attendez par la suite la fin de l'installation. Redémarrez une fois l'installation completé.
</details>

## Configuration réseau sur les VM :
<details>
<summary>Configuration réseau sur les VM :</summary>


Vous pouvez maintenant vous connectez avec l'utilisateur "client" et le mot de passe "Password_123".

![Image38](https://github.com/Hellisse/Admin-Reseau/assets/92528653/0ad3ec5f-332f-4c2d-9b0e-413630c3c01d)

Rentrez la commande `su` et le mot de passe par la suite, maintenant vous êtes en super utilisateur.

***

Utilisez la commande nmtui pour configurez le réseau.

![Image39](https://github.com/Hellisse/Admin-Reseau/assets/92528653/91abd0aa-9b06-490b-a3b1-6592ea176edc)

Sélectionnez "modifier une connexion" puis appuyez sur "modifier".

![Image40](https://github.com/Hellisse/Admin-Reseau/assets/92528653/ac505135-7964-44b5-9e0d-2deb4d99080a)

Allez dans la configuration **IPV4** et et sélectionnez "Manuel".

![Image41](https://github.com/Hellisse/Admin-Reseau/assets/92528653/7d185de5-046f-40c7-98d4-75ec2755dc4f)

***

Ensuite sélectionnez "Afficher" et mettez comme adresse après avoir cliquez sur "ajouter" **192.168.10.1/24**, comme celle que nous avions noté lors des premières étapes, donc pour moi **192.168.248.2** et comme serveur DNS **1.1.1.1**. Cliquez ensuite sur validé.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/95edaf85-5ac0-4adb-9f05-df74875f3737)

***

Vous devrez redémarrer la VM pour appliquer les changements (ou utiliser la commande `systemctl restart network`.)
Vous devriez être capable de ping `1.1.1.1` via la commande `ping 1.1.1.1` :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e0d1b571-329d-4820-8278-0a02baef4153)
</details>


## Installation des packages :
<details>
<summary>Installation des packages :</summary>


Nous allons maintenant, installez quelques outils pour vérifier que tout fonctionnera sans problèmes.

Retourner dans les paramètres de la VM et mettez "VM Network" pour le _Network Adapter_.

![Image44](https://github.com/Hellisse/Admin-Reseau/assets/92528653/3293e01c-264c-4049-8dba-7346eece4485)

Redémarrez juste après puis connectez vous en utilisant `su`.

Tapez les commandes suivantes : 

> yum install net-tools

> yum install bind-utils

> yum install lynx

Faites _TOUTES_ ces mêmes étapes pour le Serveur avec comme adresse **192.168.20.1/24** et passerelle **192.168.248.2**.
Á la différence que pour le serveur il faut la commande `yum install httpd` en plus qui nous permettra de créer un serveur web et que nous n'avons pas besoin de `yum install lynx`.
</details>

## Configuration du routeur :
<details>
<summary>Configuration du routeur :</summary>


On va maintenant ajouter le routage IP sur la VM router. Rendez-vous sur le VM du routeur et connectez, ensuite utilisez la commande `su`. Utilisez la commande `vi /etc/sysctl.conf` Appuyez sur **i** et ajouter la ligne `net.ipv4.ip_forward = 1`. Appuyez ensuite sur **echap** puis entrez "ws" et appuyez sur **entrer**

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/94e78ced-fcb2-45a1-a197-c483afc281af)

Utilisez ensuite la commande `sysctl -p /etc/sysct.conf` et ensuite `service network restart`.

On peut maintenant utiliser la commande `nmtui` et d'abord configurer l'interface *ens224* avec comme adresse IP `192.168.20.254` et DNS `1.1.1.1`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3f38930a-2e4e-4a44-b5d9-a4146222fc86)

Et maintenant aller dans **ens256** et cette fois mettre l'IP `192.168.10.254`, le DNS reste le même.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b8b078b5-539c-45d0-835a-f083a6366ad9)

Vous pouvez retourner sur le client et le serveur pour leur changer leur **Default Gateway** et mettre respectivement les adresses `192.168.10.254` pour le client et `192.168.20.254` pour le serveur. N'oubliez pas la commande `systemctl restart network` pour que les modifications soient prises en compte.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/763e57b4-bb35-48b7-872b-6af45ad3b841)


On va maintenant activer la NAT sur le Router et autoriser les requêtes HTTP. Utilisez ces 3 commandes :
- `iptables -t nat -A POSTROUTING -o ens192 -j MASQUERADE`
- `firewall-cmd --zone=public --add-masquerade`
- `firewall-cmd --reload`
</details>


## Configuration du serveur web :
<details>
<summary>Configuration du serveur web :</summary>
Sur le serveur, il faut autoriser les requêtes vers le port 80 (HTTP), on va utiliser ces commandes :
- `firewall-cmd --add-port=80/tcp --permanent`
- `firewall-cmd --reload`
On va maintenant configurer le serveur HTTP via la commande `vi /etc/httpd/conf/httpd.conf` et modifier ajouter la ligne suivante :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7ee1c0f2-6d1e-4be0-855b-4b3fd64564f2)

Le serveur web peut enfin démarrer via la commande `systemctl start httpd`
</details>

## Test sur le client :
<details>
<summary>Test sur le client :</summary>


Une fois sur le client vous devriez être capable d'afficher la page web via la commande `curl http://192.168.20.1`
![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f81dcd16-7655-4e8e-a7a5-fe4df2666478)
</details>






