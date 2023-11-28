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

## Gestion de l’AD avec la console ADUC
<details>
<summary>Gestion de l'AD avec la console ADUC</summary>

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

Cliquez sur "*Advanced*"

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

Il vous demandera vos informations de connexion, mettez celles que vous mettez pour vous ouvrir votre session et cliquez sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3fadfda2-dbb8-4394-8594-18452f99dfa0)

Il est possible que une fois avoir cliquez sur "*Ok*" tous les panneaux se ferment. Retournez juste au menu "*Rename this PC (advanced)*" et des panneaux pour vous dire "*Welcome to the domain ..*" devraient apparaître, vous avez réussi, il ne reste plus qu'à redémarrer le pc pour appliquer les changements.
</details>

## Sécurisation des comptes
<details>
<summary>Sécurisation des comptes</summary>

On va, maintenant, obliger les utilisateurs à avoir un mot de passe fort afin de sécuriser leur compte. 
Rendez-vous sur le serveur et tapez dans la barre de recherche Windows "*gpmc.msc*" et sélectionnez le script.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/aa2aef9b-4460-4296-bb3d-6d437519fad0)

Dans le nouveau pane, déroulez "*Forest <votre domaine>*" -> "*Domains*" -> "*<votre domaine>*", faites un clique droit sur "*groupes*" et sélectionnez "*Create a GPO in this domain, and link it here...*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d7f7cde1-9bd7-4105-bc3e-9ee550a4b2d3)

Vous devez, maintenant, nommer votre GPO, il concerne les groupes, donc on va le nommer "*groupes*". Il n'est pas nécessaire de changer l'option "*Source Starter GPO*". Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ce5c20a0-b7b2-40e6-a097-7d6889488f20)

Faites, maintenant, un clique droit sur le GPO nouvellement créé et sélectionnez "*edit*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/12adf569-f704-449c-b669-51dff45ca26e)

Dans le nouveau panel, déroulez les options suivantes : "*Computer Configuration*" -> "*Policies*" -> "*Administrative templates*" -> "*System*" -> "*Time services*" -> "*Time providers*". Et faites un double clique sur "*Configure NTP client*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6e8612ea-24cb-4be7-a234-9dcf92ac5849)

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4be6c6b3-305f-43b8-94b3-01eda5d95971)

On va juste cocher "*enabled*" et cliquez sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/25f64030-5828-4c17-90e9-bed19047627c)

On va, maintenant, lié le GPO avec l'OU "*ordinateurs*". Retournez sur le panel "*Group Policy Management*" et faites un clique droit sur "*ordinateurs*" et sélectionnez "*Link an Existing GPO ...*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/570f0418-61bd-4b4b-ab99-0bcb53274b71)

Dans le nouveau panel, vérifiez que le domaine soit toujours le bon. Sélectionnez le GPO "*groupes*" que nous venons de créer et cliquez sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7ce9fb41-dd7b-427f-b1b1-fdb54d625faf)

Maintenant, que le GPO est attribué aux bonnes OU, on va le configurer. Faites un clique droit dessus et sélectionnez "*edit*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f40222fa-80d1-4a5a-a9e6-4d431e1eda7b)

Déroulez les menus : "*Computer Configuration*" -> "*Policies*" -> "*Windows Settings*" -> "*Security Settings*" -> "*Account Policies*". Et double cliquez sur "*Password Policy*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/bd1f8baf-c9a2-4447-98d0-16dff27ab726)

<details>
<summary>Vous avez les sécurités suivantes à appliquer à vos mot de passe :</summary>

- Enforce password history : Définit le nombre de fois qu'un utilisateur dois changer de mot de passe avant de pouvoir remettre un mot de passe qu'il avait précédemment configuré.
- Maximum password age : Définit le nombre de jours qu'un utilisateur peut garder le même mot de passe avant de devoir le changer.
- Minimum password age : Définit le nombre de jours qu'un utilisateur doit garder son mot de passe avant de pouvoir le changer.
- Minimum password length : Définit le nombre minimum de caractères du mot de passe.
- Minimum password length audit : Définit la taille minimum du mot de passe avant que les alertes d'audits commencent.
- Password must meet complexity requirements : Définit si le mot de passe doit contenir :
   - 6 caractères,
   - Contient des caractères d'au moins 3 catégories sur les 4 suivantes :
      - Lettre en majuscule,
      - Lettre en minuscule,
      - Un des 10 chiffres,
      - Un caractères non-alphabétique.
- Relax minimum password length limits : Définit si la taille minimum des mots de passes peut être étendue au delà des 14 caractères maximum.
- Store passwords using reversible encryption : Définit si le stockage des mot de passe est chiffré.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6cbcb854-6aef-4d6d-94c8-af0dd1434392)

</details>

Activez les sécurités qui vous semblent correct et voilà vos comptes sécurisés.
</details>

## Connexion à distance :
<details>
<summary>Connexion à distance</summary>

On va, maintenant, faire en sorte que les VMs serveur et client soient accessible via la connexion à distance (*Remote Desktop*).
On va commencer par le serveur, rendez-vous dans la barre de recherche windows et tapez "*Remote*". Vous devriez voir les options de "*Remote Desktop*", cliquez sur "*Remote desktop settings*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/5353730f-8724-4568-9152-89cca571c280)

Mettez sur "*On*" l'option "*Enable remote desktop*". Un panneau s'ouvrira pour vous demander de confirmer, cliquez sur "*Confirm*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/5d657be9-4f5b-4b6e-b020-a48224f957fd)

Sur votre vraie machine, ouvrez une application de remote desktop, personnellement je vais prendre celle par défaut de Windows.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/395fa1ba-1f3b-4a88-8011-d5ad0f3104bf)

Une fois dans l'applicatio, assurez vous de pouvoir éditer le nom d'utilisateur. Sur l'application de Windows il faut cliquez sur "*Afficher les options*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b0627ee5-28d4-41d5-b3a6-8749c459e9da)

Pour le champ ordinateur, vous avez 2 choix : 
- le nom de l'ordinateur
- l'adresse IP de l'ordinateur
Personnellement, je prendrai l'adresse IP, car c'est avec elle qu'on manipule depuis le début, donc on la connait bien. 
<details>
<summary>Cependant, si vous voulez utilisez le nom de l'ordinateur, Windows vous aide en vous disant ce que vous devez marquer</summary>
Retournez dans les paramètres de remote desktop (*où vous avez activé l'option*) et vous verrez ce texte en dessous de "*How to connect to this PC*" : "*Use this PAC name to connect from your remote device:*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/13bebe5e-836a-42c8-b8ae-b969b6f3c182)

</details>
De retour, sur l'application de remote desktop, sur le champ "*Nom d'utilisateur*" vous allez devoir utiliser que celui de votre session pour vous connecter au serveur. C'est le même que vous voyez sur cette page :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c9b6afca-be45-4341-a563-db704feffad5)

Cliquez ensuite sur "*Connexion*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/250c0d52-c7e5-4145-b48f-84583ad90e3b)

Il vous demandera un mot de passe, c'est encore une fois le même que celui dont vous avez besoin pour vous connectez à la session.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d7dd5a47-3140-4b5f-a2f3-b61f40e10aa1)

Cliquez ensuite sur "*Ok*". Un nouveau panneau pour vous prévenir que ce n'est pas possible d'avoir l'identité du serveur à distance, apparaîtra. Cliquez sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b6ca7dc9-d721-43f5-8e06-240dfafe51d9)

Vous voilà maintenant connecté à distance ! Répétez ces étapes pour le client et les 2 VM seront accessibles via le bureau à distance.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ca6de573-4df0-4a6d-86fe-400a88059106)

</details>

## Scripting :
<details>
<summary>Explication des scripts utilisés</summary>

### Liste des scripts
<details>
<summary>Liste des scripts</summary>

<details>
<summary>Script 1 : Ce script a pour but d'automatiser la création d'utilisateur dans l'AD</summary>

**Code** : 
```powershell
$utilisateurs = Import-Csv -Path "C:\CSV\create_users.csv"
$domain = "3TL2-1.lab"

foreach ($utilisateur in $utilisateurs) {
    $nom = $utilisateur.Nom
    $prenom = $utilisateur.Prenom
    $login = $utilisateur.Login
    $email = $utilisateur.Email
    $motDePasse = $utilisateur.MotDePasse

    Write-Host "Création de l'utilisateur : $prenom $nom ($login)"

    try {
        New-ADUser -Name "$prenom $nom" -SamAccountName $login -UserPrincipalName "$login@$domain" -GivenName $prenom -Surname $nom -EmailAddress $email -AccountPassword (ConvertTo-SecureString -AsPlainText $motDePasse -Force) -Enabled $true -ErrorAction Stop
        Write-Host "Utilisateur créé avec succès : $prenom $nom ($login)"
    } catch {
        Write-Host "Erreur lors de la création de l'utilisateur : $prenom $nom ($login)"
        Write-Host $_.Exception.Message
    }

}

Write-Host "Les utilisateurs ont été créés avec succès."
```
</details>

<details>
<summary>Script 2 : Ce script a pour but de désactiver automatiquement des comptes utilisateurs AD</summary>

**Code** : 
```powershell

$csvPath = "C:\CSV\disable_users.csv"
$userData = Import-Csv $csvPath

foreach ($user in $userData) {

    $username = $user.Username
    Disable-ADAccount -Identity $username

    Write-Host "Le compte utilisateur $username a été désactivé."
}
```
</details>

<details>
<summary>Script 3 : Ce script a pour but de débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
tentatives de login erroné.</summary>

**Code** : 
```powershell

$usernameToUnlock = Read-Host "Entrez le nom d'utilisateur à débloquer"

if ((Get-ADUser -Filter {SamAccountName -eq $usernameToUnlock}).LockedOut) {
    Unlock-ADAccount -Identity $usernameToUnlock

    Write-Host "Le compte utilisateur $usernameToUnlock a été débloqué."
} else {
    Write-Host "Le compte utilisateur $usernameToUnlock n'est pas verrouillé."
}
```
</details>

<details>
<summary>Script 4 : Ce script a pour but de modifier automatiquement des informations sur des comptes utilisateurs</summary>

**Code** :
```powershell

$csvPath = "C:\CSV\unbock_users.cvs"
$userData = Import-Csv $csvPath

foreach ($user in $userData) {
    $username = $user.Username
    $newFirstName = $user.NewFirstName
    $newLastName = $user.NewLastName
    $newEmail = $user.NewEmail

    $existingUser = Get-ADUser -Filter {SamAccountName -eq $username}

    if ($existingUser) {
        Set-ADUser -Identity $username -GivenName $newFirstName -Surname $newLastName -EmailAddress $newEmail
        Write-Host "Les informations du compte utilisateur $username ont été mises à jour."
    } else {
        Write-Host "Le compte utilisateur $username n'a pas été trouvé dans Active Directory."
    }
}
```
</details>
</details>

### Explication commune :
<details>
<summary>Explication communes</summary>

1. **Chemin du CSV :** Le chemin du fichier CSV est défini pour indiquer l'emplacement du fichier contenant les informations nécessaires.

   Source : Scripts 1-4, lignes avec `$csvPath = "chemin"`

2. **Importation des données CSV :** Les données du fichier CSV sont importées dans une variable pour être traitées par le script.

   Source : Scripts 1-4, lignes avec `$userData = Import-Csv $csvPath`

3. **Boucle de traitement :** Une boucle est utilisée pour itérer à travers chaque ligne du fichier CSV, permettant le traitement de chaque ensemble d'informations.

   Source : Scripts 1-4, lignes avec `foreach ($user in $userData) {...}`

4. **Récupération des informations :** Les informations de chaque utilisateur sont extraites du fichier CSV pour être utilisées dans le script.

   Source : Scripts 1-4, lignes avec `$username = $user.Username`, `$newFirstName = $user.NewFirstName`, etc.

5. **Modification des informations dans l'AD :** Les informations du compte utilisateur dans Active Directory sont modifiées en fonction des données extraites du fichier CSV.

   Source : Scripts 1, 4, lignes avec `Set-ADUser -Identity $username -GivenName $newFirstName -Surname $newLastName -EmailAddress $newEmail`

6. **Affichage du message :** Un message est affiché pour indiquer le résultat de l'opération, que ce soit une modification d'informations, une désactivation de compte, un déblocage, ou autre.

   Source : Scripts 1-4, lignes avec `Write-Host "Les informations du compte utilisateur $username ont été mises à jour."`

7. **Vérification de l'existence :** Avant de modifier les informations, le script vérifie si l'utilisateur existe déjà dans Active Directory.

   Source : Scripts 4, lignes avec `$existingUser = Get-ADUser -Filter {SamAccountName -eq $username}`

8. **Affichage du message si l'utilisateur n'est pas trouvé :** Si l'utilisateur n'est pas trouvé dans Active Directory, un message spécifique est affiché.

   Source : Script 4, lignes avec `Write-Host "Le compte utilisateur $username n'a pas été trouvé dans Active Directory."`
</details>
</details>

## Création des tâches :
<details>
<summary>Création des tâches</summary>

On va, maintenant, créer des tâches et les lier aux scripts créer au point précédent.
Rendez vous sur le serveur et tapez dans la barre de recherche et tapez "*Task Scheduler*". Cliquez dessus.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/830fb29f-0030-4080-b9a6-88a41fa09cbc)

Cliquez sur "*Create basic task*" afin de créer une nouvelle tâche.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f507ec7b-58a0-46cf-bf1a-d7d0788d068e)

Donnez un nom à votre tâche à l'emplacement "*Name*" et une description à l'emplacement "*Description*". Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/40c8ddf7-fc74-4a76-a800-e68d8529057f)

Laissez sélectionner "*Daily*" afin que la tâche s'exécute à chaque jour et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/90f98c70-2c85-4c18-bbe6-e5dfa447a65e)

Laissez les valeurs par défaut afin que l'évènement se produise bien une fois chaque jours à l'heure spécifiée. Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8632182b-bb7f-4e09-8c58-871f7879c3a3)

Laissez cocher l'option "*Start a program*", ici notre programme sera notre script. Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/445f562c-bf10-4c82-a2a1-3c81e2daa295)

Cliquez sur "*Browse*" pour aller chercher le chemin vers le script adéquat, nous n'allons pas utiliser les autres champs. Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/630dbacb-a792-45ff-95ef-a39f1f413ee7)

Le dernier panel nous permet de visualiser l'ensemble des paramètres, si tout est bon, cliquez sur "*Finish*". 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/90e9be0e-52e9-49ea-8534-ad15dff4bd68)

Faites de même pour les autres scripts.
</details>