Pour commencer notre infrastructure, il nous faut tout d'abord trois composantes :

* [Télécharger l'outil VM (Virtual Machine) Workstation](https://www.vmware.com/fr/products/workstation-pro/workstation-pro-evaluation.html)

* [Télécharger un hyperviseur ESXi VM Ware](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi8)

* [Télécharger CentOS 7 ISO](https://ftp.belnet.be/mirrors/CentOS/7/isos/x86_64/)


***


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

## Configurez la machine ESXI

![Image3](https://github.com/Hellisse/Admin-Reseau/assets/92528653/029b5752-1804-4f23-8e53-976057d6e7a0)

Lancez la machine virtuelle, vous devriez arrivé sur l'interface ci-dessus.

Acceptez les termes suivant jusqu'à arriver à la page d'initialisation du "_ROOT password_" (mot de passe du racine). Choisissez le mot de passe de votre choix, mais gardez en tête que les caractères rentrez ne sont pas forcément les caractères décris sur votre clavier. Dans note cas, nous prendrons le mot de passe **password_123**.

![Image4](https://github.com/Hellisse/Admin-Reseau/assets/92528653/44c4e830-ad4a-4331-8d75-93ccc9ab515f)

Après votre choix de mot de passe, un reboot de l'installation sera nécessaire (il le vous sera demandez dans les interfaces suivantes). Vous devriez arrivez à une page de hosting après ca finalisation.

![Image5](https://github.com/Hellisse/Admin-Reseau/assets/92528653/b6a2682c-05e5-4686-a868-e1d182a6a837)

***

Une adresse vous est normalement donnez sur la page du hosting, vous pouvez vous connectez à l'IP en question.

Il se peut qu'une page vous confirmant que ce site est dangereux apparaissent, sélectionnez les paramètres avancés puis cliquez sur l'option pour accéder au site.

Par la suite, vous devriez arrivé sur une page vous demandant le mot de passe initialisez sur l'interface du root (le fameux _password_123_) ainsi qu'un pseudo d'utilisateur.

* User name : root
* Password : password_123

![Image6](https://github.com/Hellisse/Admin-Reseau/assets/92528653/7be4e5a3-7a9b-4975-80f3-9c620dc627bc)

***

Il reste une dernière chose à faire sur VMWare, il vous est demandez de d'abord fermer la machine virtuelle.

Nous allons maintenant rajoutez de l'espace de stockage pour les futurs machines virtuelles, rendez-vous dans l'onglet VM est sélectionnez "settings".

![Image7](https://github.com/Hellisse/Admin-Reseau/assets/92528653/75ad60bb-d1df-4d2f-b687-1521cf4020c2)

Vous pouvez ensuite sélectionnez "Add" comme sur le screenshot ci-dessous.

![Image8](https://github.com/Hellisse/Admin-Reseau/assets/92528653/88362ae5-40d2-48ee-9703-aad612d261c2)

Cliquez sur "Hard disk" et sur "next" par la suite. Vous devriez atteindre un panel vous demandant un type de disque (Normalement **Select a disk type**) dont vous ne devez pas changer, laisser le sur _SCSI_.

1. Dans ce nouveau panel "Select Disk", laissez l'option "Create a new virtual disk" et cliquez sur "next".

2. Dans le panel « Specify Disk Capacity », sélectionnez 60 GB et sélectionnez "Split virtual disk into multiple files".

3. Vous pouvez passez les prochains panels et finir la configuration.

![Image9](https://github.com/Hellisse/Admin-Reseau/assets/92528653/5dbcdee0-d8e3-4e06-abf0-d1755b53017a)

***

On peut maintenant redémarrez la machine virtuelle et se rendre sur le panel principale du site. La première étape avant d'installez les machines virtuelle **Centos-7** est de créer un disque de stockage.

1. Cliquez sur l'onglet storage.

![Image10](https://github.com/Hellisse/Admin-Reseau/assets/92528653/876e1375-7b0d-492e-bf84-a2cae2e188be)

2. cliquez sur "new datastore".

![Image11](https://github.com/Hellisse/Admin-Reseau/assets/92528653/24dc8cb9-018d-459d-9ebf-e404d125e898)

3. Cela devrait vous dirigez vers un panel "Select creation type" où vous devriez simplement cliquez sur "next". Nous allons, pour le nom, le nommer "datastore-60". Tapez next par la suite.

![Image12](https://github.com/Hellisse/Admin-Reseau/assets/92528653/e4ef6096-f128-47bc-a9d2-67a2a36b14aa)

4. Dans le panel "Select partitioning options" cliquez sur "next" et ensuite sur "Finish".

Nous pouvons désormais créer nos machines virtuelles.

***

Ouvrez l'onglet "Virtual machines" et cliquez sur "create/register"

![Image13](https://github.com/Hellisse/Admin-Reseau/assets/92528653/ba874aac-8fce-4fea-a1e6-e80a7832d64f)

