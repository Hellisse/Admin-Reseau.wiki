## Configuration serveur DHCP
<details>
<summary>Configuration serveur DHCP</summary>

Commencez par aller dans l'onglet "*DHCP*" dans le panel "*Server Manager*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4e900f09-cd47-4c52-ba6a-cf4396a170fd)

Faites un clique droit sur le nom de votre serveur et sélectionnez "*DHCP Manager*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0d6bf703-19da-47b1-a04d-0b67e79ec726)

Dépliez le nom de votre serveur et cliquez sur "*IPV4*", cliquez ensuite sur l'ordinateur vert nommé "*New Scope*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/1549bd71-674b-4392-8d61-4fdf8fa7afe9)

Dans le nouveau panel, cliquez sur "*Next*". On va, maintenant, nommé le scope et lui donner une description afin de l'identifier facilement. Il n'y aura qu'un donc le nom n'a pas vraiment d'importance. Une fois que vous l'avez nommé et donné une description, cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7fd8e050-4de0-4601-a17d-4feeb0dd5c34)

On va, maintenant, configurer le pool dhcp : 
- Start IP address : représente la première adresse IP du réseau pouvant être obtenue
- End IP address : représente la dernière adresse IP obtenable.
On commencera à l'iIP `.2` (*la `.1` étant celle du serveur*) et on ira jusque la `.253` (*la `.255` étant dédiée au broadcast et la `.254` à la default gateway*). 
On se trouve dans le même réseau que le serveur, donc les 3 premiers octets seront les mêmes.
Il faut définir le "*Subnet mask*" en `255.255.255.0`, le réseau étant un `/24`. Et le length, on le laissera par défaut. Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/58d1a368-7555-47b5-8793-dce041094c18)

Pour le prochain panel, c'est la configuration des IP qui ne seront pas données. Dans notre cas, nous n'avons pas d'IP à ne pas donner, on peut donc cliquez sur "*Next*" sans rien configurer.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3f6656e3-59da-451a-8304-fd51d1108378)

Le prochain panel permet de configurer le nombre de jours qu'un appareil garde son IP, la valeur par défaut (*8 jours*) est tr!s bien. On peut cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/527f2b25-6cb3-408d-89ff-01de3fdb6296)

Pour le prochain pane, laissez sélectionné "*Yes, I want t configure these option now*". Et cliquez sur "*Next*". C'est une option qui nous demande si l'on veut configurer le DNS ou encore la default gateway, dans notre cas, oui.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ee5e9a24-d7df-47ae-b931-07f3cf68c8e0)

Ce panel nous permet de configurer la passerelle par défaut. Les 3 premiers octets sont les mêmes que ceux de votre serveur et le dernier est `.254`. Cliquez sur "*Add*" après avoir entré l'IP et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8affbe77-babd-4a5f-94c7-fe5f7dc85c43)

Le nouveau panel vous permet de configurer le serveur DNS. On ne va pas toucher à "*Parent Domain*", par contre on va ajouter comme IP celle du serveur active directory (*donc la machine sur laquelle vous êtes*) qui fait aussi serveur DNS. Il est possible que l'IP soit déjà ajoutée. Vous ne devez alors rien faire que cliquer sur "*Next*". Cependant, il se peut qu'une autre soit mise (*qui termine par `.254`*) supprimez la absolument.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/064c9bf1-24be-4a48-8248-97052eea91f7)

Le prochain panel permet de configurer le Wins Server, on n'en a pas besoin, on peut donc directement cliquez sur "*Next*". 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e090cadf-16e7-4502-ad18-27ef35de2ff6)

Le prochain panel nous propose d'activer le scope, pour qu'il soit fonctionnel il doit être activé. On va donc coché "*Yes, I want to activate this scope now*". Cliquez ensuite sur "*Finish*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c2f6a0bc-d704-4433-b0b5-52417addb6d4)

De retour sur le panel, vous devriez voir ce message apparaître :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/02506012-93ff-47e8-a2e9-bd420f828d16)

Cliquez sur "*More...*". Ensuite double-cliquez sur "*Complete DHCP configuration*". Cliquez ensuite sur "*Next*", sur "*Commit*" et sur "*Close*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6ca730d8-8de6-4518-8da8-bf7124828706)

</details>

## Configuration DHCP sur le client
<details>
<summary>Configuration DHCP sur le client</summary>
Nous allons, maintenant, ajouter le client dans le domaine de l'active directory. Pour se faire, allumez la VM du client et connectez vous (*n'éteignez pas la VM serveur*). Avant tout, il faut être sûr que celui-ci obtienne bien une adresse IP via le serveur DHCP qu'est l'active directory, car il enverra des informations supplémentaires comme le DNS.

Une fois sur le client, ouvrez le panel. Sélectionnez "*Local Server*" et double cliquez sur le lien à côté de "*Ethernet0*". Il est fort probable que vous n'ayez pas le même texte que moi sur le lien, si c'est le cas c'est que votre client n'est pas configuré pour recevoir une IP de manière automatique. C'est ce que nous allons faire.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a0370a5e-96e4-45f2-a812-a8dfacc17ef7)

Pour configurer l'interface (*ici Ethernet0*) qui va recevoir les informations via le serveur DHCP on va faire un clique droit dessus et sélectionnez "*Properties*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c3e95eee-81a3-40c5-b341-999fffb8303e)

Dans ce nouveau panel on va sélectionner les options IPv4 aussi nommée "*Internet Protocol Version 4 (TCP/IPv4)*" et cliquez sur "*Properties*" pour les paramétrer.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e3f64f09-35f6-4435-b501-499bd89e838f)

Sur le nouveau panel, il faut que les 2 options suivantes soient cochées :
- "*Obtain an IP address automatically*" : afin d'obtenir les 3 informations décrites en dessous de manière automatique
   - "*IP address*"
   - "*Subnet Mask*"
   - "*Default gateway*"
- "*Obtain DNS server address automatically*" : afin d'avoir d'obtenir l'adresse IP du serveur DNS automatiquement.
Quand les 2 options sont cochées, cliquez sur "*Ok*" et sur "*Close*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/66112990-5fe5-4658-9480-93b96f3ecb33)

Afin de bien appliquer ces changements, on va redémarrer l'ordinateur. Une fois redémarré, ouvrez le terminal Windows en tapant `cmd` dans la barre de recherche.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/36fe9adb-b95d-4b26-a49e-d4ad35a5563d)

Pour vérifier que nous avons bien récupérer les informations du serveur DHCP, on va taper la commande `ipconfig`. Vous devriez avoir ce résultat :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/bc933b7e-dbd3-40f8-8d47-fe7f9452624d)

vérifiez les informations suivantes :
- "*Connection-specific DNS Suffix*" : il devrait être défini comme à l'étape suivante :
<details>
<summary>Domain Name and DNS Servers (option parent domain)</summary>
<img src="https://user-images.githubusercontent.com/67206102/283586053-8ff81954-fc20-4053-b3e5-60d730f17666.png"/>
</details>
- "*IPv4 Address*" : le dernier octet ici n'est pas très intéressant (*sur mon screen le `.2`*), ce que nous voulons être sûr est qu'il ait bien les 3 même premiers octets que le serveur active directory (*pour vérifier, vous pouvez taper cette commande dans un terminal du serveur*).
- "*Subnet Mask*" : le masque quant à lui devrait être toujours `255.255.255.0`, car nous nous trouvons dans un serveur en `/24`.
- "*Default Gateway*" : les 3 mêmes premiers octets que le serveur et se terminant par `.254`.
</details>

## Ajout du client dans le domaine
<details>
<summary>Ajout du client dans le domaine</summary>
Pour cette étape, on va rester dans la VM client, on va maintenant ouvrir l'explorateur de fichiers. Et faire un clique droit sur "*This PC*" et cliquez sur "*Properties*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/995ddb28-95ec-497f-960d-7b86ae2d818f)

Scrollez jusqu'à voir "*Rename this PC (advanced)*" et cliquez dessus.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6a28cc6b-5005-4395-8240-c6962010e904)

Si vous le souhaitez, vous pouvez changer la description l'ordinateur, mais le plus important est de changer le domaine, via le bouton "*Change*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/05fe2915-0166-4ab3-a776-ba5e4b51d8f6)

Encore une fois, si vous le souhaitez, vous pouvez changer le nom de l'ordinateur (*mais sachez ce que vous faites*), mais ce qui est important est son domaine. Cochez l'option "*Domain*" au lieu de l'option "*Workgroup*" qui était coché par défaut. Et écrivez le domaine de votre DHCP (*celui que vous voyiez lors de la commande `ipconfig`*). Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/37a29fd5-b80c-450d-a5a5-6278039cd085)

</details>

## Gestion de l’AD avec la console ADUC
<details>
<summary>Gestion de l'AD avec la console ADUC</summary>

Rendez-vous à la page de gestion de l'ESXi à l'adresse [`https://172.31.201.10`](https://172.31.201.10). Allez dans l'onglet de gestion de machine virtuelle.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/99c906cd-48ef-47fb-8bd0-2d6632f079d4)

Allumez toutes les VMs

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7d5790c1-f3ab-4d5b-b14c-1bd5d3216d06)

Sur le serveur Windows, dans serveur manager cliquez sur Tools ensuite sur "*Active directory users and computers*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/97638816-e7d7-4040-a45b-67f0520fb8cd)

Nous allons créer des "**Organizational Units**" (ou OU). Faites un clique droit sur le nom de votre groupe, cliquez sur "*New*" et sur "*Organizational Units*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f54632ca-fa66-4952-b2d3-a269ae38decd)

Le premier s'appelera "*utisateurs*". Cliquez sur "*Ok*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f1f7d9a9-e073-4d38-9a1c-ec9d8f66c2c4)

Faites la même démarche en les nommant, ensuite, `groupe` et `ordinateurs`. 
Faites ensuite un clique droit sur l'OU "*utilisateurs*" et cliquez sur "*New*" et "*user*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/91bab6e4-d040-4f77-9a68-38b84a3af397)

Paramétrez-le avec vos informations, cliquez ensuite sur "*Next*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c8f2c81a-6bf0-43f4-972a-51187d96a811)

Configurez maintenant un mot de passe, décochez toutes les options et laissez juste cochée l'option "*Password never expires*", cliquez sur "*Next*" et sur "*Finish*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/078892fa-81f2-4896-a416-b4c0b2d7da3a)

On va maintenant créer un groupe. Cliquez droit sur "*group*", "*New*" et "*Group*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/92914c90-69e8-4f5b-8984-38fa47c31057)

Nommez le `étudiants` et cliquez sur "*Ok*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a00f8ace-9ce3-4719-81bd-deee866d35b1)

On va maintenant ajouter notre utilisateur au groupe "étudiants". Faites un clique droit sur votre utilisateur et faites "*Add to a group*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/86bb7b69-3574-45cb-8889-5dc64fa249ee)

Cliquez sur "*Advenced*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b60c1514-8cdd-4f31-a3d6-9c7fde89c616)

Dans le champ à côté de "*Start with*" écrivez "étudiants" et cliquez sur "*Find Now*", sélectionnez le groupe trouvé et cliquez sur "*Ok*" et encore une fois sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/705c5767-f197-4e45-8089-9cb9613a0fd3)

Dans la console du client, assurez vous que le serveur active directory soit son serveur DNS via la commande `ipconfig /all`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/875bfb00-0b68-444d-a166-c28f9285358d)

Sur le serveur de retour dans le menu ADUC (*Active Directory Users and Computers*). Allez dans l'onglet "*Domain controllers*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/29bad9c1-37bb-417d-a4ed-7af5cfe84678)

Faites un "*glisser déposer*" avec l'ordinateur vers le groupe "*ordinateurs*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/39362b93-dd3f-4267-aeba-105815921cd4)

Cliquez sur "*Yes*" après le "*glisser déposer*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/077e81c4-82f1-4a8d-888d-7d3bc47252e2)

Il devrait, maintenant, se trouver dans l'OU "*ordinateurs*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/127c9c23-74f3-4884-832a-1f1fc232a942)


On va, maintenant, vérifier que nous pouvons nous connecter avec les infos administrateurs du serveur sur le poste client. Fermez la session (s'il y en une d'ouverte) sur le poste client
</details>