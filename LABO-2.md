## Installer le VPN
<details>
<summary>Installer le VPN</summary>

La première étape est d'installer un VPN afin de pouvoir passer se connecter au réseau et passer le firewall. Ici nous prendrons [OpenVPN](https://openvpn.net/community-downloads/). Nous allons prendre la version qui convient à notre appareil, ici je vais prendre celle-ci :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/11ebac41-d293-4a60-a1db-3a754763c97e)

Si vous êtes sur MAC, vous devrez suivre ce [lien](https://openvpn.net/client-connect-vpn-for-mac-os/).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/cfc288d8-ecef-41af-8e45-b3f4af8667f0).

Maintenant que vous avons l'installateur du VPN, nous allons l'installer. Exécutez le fichier que nous venons de télécharger et cliquez sur "*Install now*" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d9f440d8-ca03-4499-a946-09dd3315797b)
</details>


## Configurer le VPN
<details>
<summary>Configurer le VPN</summary>

Une fois l'installation terminée, nous allons charger le fichier de configuration. Normalement, le VPN s'est lancée en arrière plan, on peut le configurer. Pour se faire, cliquez sur la flèche dans votre barre de tâches Windows et faites un clique droit sur l'icone d'ordinateur. Cliquez ensuite sur "*Configurer*" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/dab063af-20a4-448b-adb4-88583827a655)

Rendez-vous dans le panel "*Avancé*" et préciser le chemin vers le dossier où se trouve le fichier `.openvpn`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0fd40d83-e9d1-4887-b008-3e5b35ff4911)

Retournez dans le panel de la barre des tâches et cliquez cette fois sur "*Connecter*" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/efb30a43-fb12-4267-85e2-2242c0661989)

Il vous demandera un nom d'utilisateur et un mot de passe. Pour le nom d'utilisateur mettez votre matricule sous la forme `HE******` et fiez-vous au fichier Excel pour savoir votre mot de passe. Cliquez ensuite sur "*OK*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/1711925b-043d-48e1-bd43-579e8e4ce674)

La fenêtre devrait se fermer une fois que vous êtes connecté. Nous avons fini de configurer le VPN. Pour vérifier que la connexion fonctionne bien, rendez-vous maintenant à l'adresse [`https://172.31.201.50/`](https://172.31.201.50/). Vous devriez voir cette page :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/87b22a42-dcd2-4bb3-bb8f-59d50055738b)
</details>


## Prise en main ESXi 
<details>
<summary>Prise en main ESXi</summary>

Nous allons maintenant nous rendre à l'adresse [`https://hyp-01.lssystem.be/`](https://hyp-01.lssystem.be/).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4847c087-7887-4067-a26b-afb9273a22f8)

Pour les identifiants, utilisez les mêmes que pour le VPN et sélectionner pour **Realm** "*labo*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/229c735a-28ef-4af0-93f4-4e2d646271b2)

Pour savoir quel hyperviseur vous appartient, fiez-vous à l'adressage des groupes et regardez la colonne **Proxmox-used**. Pour ma part, je prendrai le `hyp-01`.

Déroulez maintenant les machines de l'hyperviseur et trouver la machine qui correspond à votre groupe sous la forme `4[id-groupe]1`. Pour ma part, je prendrai le `4101`. Pour savoir votre id de groupe, fiez-vous encore une fois à la feuille où vous avez trouver votre hyperviseur, mais regardez dans la colonne **Groupe ID**.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/49f1e925-7e2f-43d6-8a95-1e8e395be64c)

Faites un clique droit et cliquez sur "*Start*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/cfbbef82-f9b8-4d8b-b60f-74b7446ebbb5)
</details>


## Configuration IP
<details>
<summary>Configuration IP</summary>

On va maintenant attribuer une adresse IP statique. Cliquez sur "*Console*" pour ouvrir la console

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/10f5cd5d-1960-497a-af85-9acc2703fb49)

Cette fenêtre devrait s'ouvrir :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b92dce95-122a-4d9d-a7ca-70d1bb59faa5)

Appuyez sur `F2`, l'username est `root` et le mot de passe `Test1234!`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/10d73e13-62cf-4624-a2d8-1780c0e60a7a)

Rendez-vous dans "*Configure Managment Network*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3e31dc5a-3283-46f0-949a-e20c96014b2f)

Ensuite, "*IPV4 Configuration*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b55f1dbf-3701-4378-82ae-b5db3c82288a)

Sélectionnez, "*Set static IPV4 address and network configuration*". Changez aussi "*IPv4 Address*" pour que ce soit la même que la colonne **ESX1 mgmt IP**. Et changez aussi "*Default gateway*" pour avoir la même adresse IP, mais en changeant le dernier octet par `254`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b0aa3be2-169f-49d8-8e6f-1393f094d3fb)

Appuyez ensuite sur `Enter` pour valider et puis sur `Echap` et sélectionner *yes* en appuyant sur `Y`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6b95db20-85c6-462a-a368-d6859953e99c)
</details>


## Modification du mot de passe
<details>
<summary>Modification du mot de passe</summary>

Nous allons rester sur la console pour modifier le mot de passe. Appuyez sur `F2` pour vous connecter et ouvrir la configuration. Rappel le username est `root` et le mot de passe `Test1234!`. Sélectionner "*Configure password*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7cfb70e9-8e32-490c-b0f0-27654bb8423d)

Dans "*Old password*" mettez `Test1234!`. Dans "*New Password*" mettez un nouveau mot de passe, personnellement, je vais mettre `Password_123`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/61018258-f69b-4ab1-b334-51a31e32b1e0)

Appuyez sur `Enter` pour valider et `Echap` pour vous déconnecter. 
On va essayer si le mot de passe a bien été changé. Appuyez sur `F2` pour vous connectez et entrer comme username `root` et comme mot de passe votre nouveau mot de passe (*donc pour moi `Password_123`*). Vous devriez de nouveau voir le menu de configuration, vous pouvez encore vous déconnectez.
</details>

## Amélioration de la stabilité 
<details>
<summary>Amélioration de la stabilité</summary>

Il se peut que durant les dernières manipulations vous ayez remarqué quelques problèmes de connexion/stabilité. Nous allons essayer de résoudre/diminuer ces problèmes.

Rendez-vous à la page [`https://172.31.201.10`](https://172.31.201.10) et connectez-vous avec comme username `root` et votre mot de passe le nouveau que vous changé (*donc pour moi ce sera `Password_123`*). Une fois connecté, cliquez sur "*Manage*" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/555d53d2-c5bb-4809-a282-899b1d554961)

Ensuite, cliquez sur "*Services*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/136dda20-b008-4648-ac2d-48a6649d57bd)

Ensuite, scrollez jusqu'à voir "*TSM-SSH*", cliquez dessus pour le sélectionner ensuite cliquer sur "*Start*" pour démarrer le service.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ecbd08aa-d604-4207-9eaf-35d46482a98f)

Démarrez un invite de commande, tapez la commande `ssh root@[adresse-vm]`, donc chez moi ce sera `ssh root@172.31.201.10`. Il vous demandera le mot de passe, écrivez donc votre nouveau mot de passe (*donc personnellement ce sera `Password_123`*).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e5f00ca4-ba63-4108-9a54-fd439cf47f4b)

Tapez maintenant les commandes `esxcli system hostname set --host=[hostname]` et `esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:
[hostname]:1013172761:64`. Remplacez *hostname* par le nom de votre machine, donc pour moi ce sera **esx101**. Utilisez la commande `exit` pour stopper la connexion ssh.

De retour sur [`https://172.31.201.10/ui/#/host/manage/services`](https://172.31.201.10/ui/#/host/manage/services), refaites un clique droit sur "*TSM-SSH*" et appuyez sur "*Stop*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/17b73dd5-1a2f-4f04-a820-e3416e757d01)

</details>

## Configuration réseau ESXi 
<details>
<summary>Configuration réseau ESXi</summary>

Nous allons, maintenant, nous rendre à l'adresse [`https://172.31.201.10/`](https://172.31.201.10/) donc celle que vous avez configuré au point [Configuration IP](https://github.com/Hellisse/Admin-Reseau/wiki/LABO-2#configuration-ip) ou celle que vous pouvez voir à l'écran d'accueil.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/804a3655-5ad3-446f-891d-9e3162477291)

L'username sera `root` et le mot de passe le nouveau mot de passe configuré au point précédent (*donc pour moi `Password_123`*).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/98923589-d6f1-4375-9836-a368aa7e1a70)

On va maintenant configurer le VLAN id. Cliquez maintenant sur le bouton de mise en réseau :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/071c9c13-8c29-4977-9d1b-0c8747555139)

Faites un clique droit sur "*VM*" et cliquez sur "*Edit Settings*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d34c9a7a-b6bd-4384-9559-bba318879551)
 
Pour savoir l'id de votre VLAN, fiez-vous encore à l'adressage des groupes et regardez dans la colonne **VLAN**. Cliquez ensuite sur "*Save*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/45ffbbce-8d39-4efb-976b-9aa0035addfb)

Rendez-vous, maintenant, dans l'onglet "*VMkernel NICs*" et faites un clique droit sur "*SAN*" puis "*Edit Settings*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4f9162e0-2253-43d2-987e-b6bb22874a08)

Déroulez "*IPV4 settings*" et cochez "*Static*". Pour l'adresse, regarde encore dans l'adressage des groupes dans la colonne **ESX1 SAN IP** et pour le masque entrez `255.255.255.0`. Cliquez ensuite sur "*Save*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/61ad4cbd-fbaa-464b-a78b-6a7328467243)

</details>


## Configuration du stockage
<details>
<summary>Configuration du stockage</summary>

Rendez-vous, maintenant, dans l'onglet "*Stockage*", ensuite "*Adapters*" et "*Softaware iSCI*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/42de91e1-9fa2-47ae-98ce-e7e9f179ba4a)

Dans "*CHAP Authentification*" définissez sur "*Use CHAP*". Déroulez "*CHAP Authentification*". Pour le login, c'est l'ID de votre groupe (dans le "Adressage" c'est la colonne "*Group ID*"), entrez le mot de passe de votre choix.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/985d4848-abca-4e7b-b55f-2c3518cc9d7e)

Descendez jusqu'à "*Dynamic Target*" et cliquez sur "*Add dynamic target*" et mettez comme IP la `.1` du sous réseau de votre ESXI. Cliquez ensuite sur "*Save Configuration*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/90ca23bc-620d-4478-b6bc-fe18d3ad527d)

Rendez-vous, maintenant, dans l'onglet "*Datastores*" et cliquez sur "*New datastore*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/fc468440-a495-460c-a730-bdc267f80655)

Nommez le comme vous le voulez, il servira à contenir les VM. Assurez vous qu'il soit dans l'espace de stockage **TrueNAS**. Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/3b2fcb0a-fc29-417f-b31e-a2fc3718c0af)

Gardez les paramètres par défaut pour la section "*Select partioning option*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c1e8270f-2100-496c-b751-bb21034ecbe7)

Cliquez ensuite sur "*Next*" et "*Finish*". Sur la fenêtre de prévention qui vous dit que tout l'espace disque est sur le point d'être effacé, cliquez sur "*Yes*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7b0b9349-3462-4e5b-9adf-341eda836cf7)
</details>


## Installation du serveur Windows
<details>
<summary>Installation du serveur Windows</summary>


La prochaine étape est créé une machine virtuelle pour le serveur. Rendez-vous dans l'onglet "*Virtual Machine*" et faites "*Create VM*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a462081f-b3cb-4344-9bec-57da450a6429)

Dans l'onglet "*Select Creation Type*" sélectionnez "*Create a new virtual machine*", cliquez ensuite sur "*Next*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/97e6be4e-bb50-47d5-8f90-f999a3d02305)

Pour le nom de la machine virtuelle, ce sera notre serveur windows, on peut donc la nommer **Windows Server**. "*Compatibility*", on n'y touche pas. Le "*Guest OS family*", on sélectionne "*Windows*" et "*Guest OS version*", on prendra "*Microsoft Windows Serveur 2022 (64-bit)*". Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6588e0c0-88b7-4120-b704-8a0dd045d1a2)

Dans l'onglet "*Select Storage*", sélectionnez le stockage que nous avons créé au point précédent. Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8bdab74e-2879-41e2-851b-2098a0875e7b)

Dans l'onglet "*Customize Settings*". Nous changeront quelques paramètres :
- CPU : 2
- Memory : 2 GB
- Hard disk 1 : 50 GB

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/01b7a204-1a7e-4563-8227-8e51b34d9ea3)

Ensuite, scrollez jusqu'à "*CD/DVD Drive 1*" et dépliez le menu. Changez "*Host Device*" en "*Datastore ISO file*", cliquez ensuite sur "*Browse*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c936c582-02e4-4975-8116-b14b861b1002)

Dans ce nouveau menu, cliquez sur "*ISO_HYP01*" et ensuite sur "*SERVER_EVAL_x64FRE_en-us.iso*" cliquez ensuite sur "*Select*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f066df9f-a632-444f-bb27-acbc20dc94a6)

Une fois ce menu fermé, cliquez ensuite sur "*Next*" et ensuite sur "*Finish*".

On va maintenant installer les **VMWare Tools**. Faites un cliquez droit sur votre nouvel VM, passez votre souris sur "*Guest OS*" et cliquez sur "*Install VMWare Tools*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/1016d396-8d12-47c2-92a5-923081b005e0)

Normalement, votre machine virtuelle devrait avoir démarré toute seule, dans le cas contraire cliquez dessus et appuyez sur "*Power on*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8a3b6cfe-a890-4f26-aeeb-d3da027a342f)

Une petite fenêtre devrait apparaître, cliquez dessus

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b2631c6f-81c5-485f-8e6c-6c4e5e7ec28f)
</details>

## Configuration de la VMW Windows Server
<details>
<summary>Configuration de la VMW Windows Server</summary>

Une fois dans le menu, sélectionnez "*Boot Normally*" et appuyez sur "*Enter*". Cette fenêtre apparaît, appuyez vite sur n'importe quelle touche pour démarrer la machine.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0334e88e-c0a1-4849-a2dc-dfdb2a2ffb28)

Dans cette nouvelle fenêtre, changez le "*Time and currency format*" en "*Frechn (Belgium)*" et mettez le clavier de votre choix. Cliquez ensuite sur "*Next*" et "*Install Now*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0cc8b178-91e4-4eaa-81ac-170544bd926f)

Dans celle nouvelle fenêtre choisissez la version "*Standard de Windows Server*" avec l’option "*Desktop Experience*". Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/57fd91aa-cc97-4b8e-b169-135c470894d0)

Dans cette nouvelle fenêtre cochez la case pour accepter les conditions d'utilisations (n'oubliez pas de les lire 😉) et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/32e026a5-f920-4ab1-b86f-1c9059e7281b)

Sélectionnez la deuxième option pour une installation personnalisée. Et cliquez sur "*Next*". Attendez la fin de l'installation. La machine devrait redémarrer après l'installation.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c6b43760-8753-48d8-88ae-124c4dd228d9)

Après le redémarrage, vous devez définir votre mot de passe. Cliquez ensuite sur "*Finish*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/39b8e456-7d86-4052-8de0-a4a22cbb89dc)

Sur cette fenêtre appuyez sur `alt+ctrl+delete`. 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c69a230c-9d86-4431-afa2-08bd7874d9ed)

Mettez ensuite votre mot de passe définis précédemment. Une fois connecté, **Server Manager** devrait s'ouvrir.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4a0c76fb-da28-44bd-95b1-e617b2945c6e)

Cliquez sur "*Configure this local server*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b934c10f-5b3d-474c-929c-de74313cedce)

Cliquez sur "*IPv4 address assigned bu DHCP, IPv6 enabled*" afin de configurer l'IP du serveur.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/8367412d-ed17-43ca-a3a1-d662c0ab8eb4)

Faites un clique droit sur "*Ethernet0*" et cliquez sur "*Properties*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f72d702d-0e76-4c2e-98c3-9e05bf8b313d)

Cliquez sur "*Internet Protocol version 4 (TCP/IPv4)*" et cliquez sur "*Properties*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4727a8f9-7f13-474f-aa25-7dd2731ea149)

Dans ce nouveau menu cochez "*Use the following IP address*". Pour configurer cette étape fiez vous à l'adressage des groupes à la colonne **VM subnet** afin d'avoir le subnet, pour l'adressage gérez comme vous voulez tant qu'il est dans ce subnet. Il se trouve dans un réseau en `/24`, vous pouvez mettre donc `255.255.255.0` pour "*Subnet mask*". Pour "*Default gateway*" se sera la même chose que l'adresse IP, mais en remplaçant le dernier octet par `.254`.
Il sera son propre serveur DNS, donc pour la partie "*Prefered DNS Server*" vous pouvez remettre la même IP. Si vous le souhaitez vous pouvez mettre le DNS de Google (`8.8.8.8`) pour "*Alternate DNS server*". Cliquez ensuite sur "*OK*". Ensuite "*Close*" sur le fenêtre d'avant.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f7f81220-bd12-422d-aee9-f9a66b37f1b1)

On va maintenant configurer le fuseau horaire. De retour sur cet écran, localisez "*Time zone*" et cliquez sur "*(UTC-08:00)*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b76d7ee9-7983-4de4-8861-6e86b7b509a7)

Cliquez sur "*Change time zone ...*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f9405276-d6c1-4ad4-a554-d85fb823ccb7)

Ouvrez le menu déroulant, localisez et cliquez sur "*(UTC+01:00) Brussels, Copenhagen, Madrid, Paris*". Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d37abbe0-b453-4f56-9917-a0560120a5e1)

On va retourner sur le dashboard, cliquez sur "*Dashboard*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/9ea12681-7af4-4103-92e1-9edcd0de79fa)

Cliquez ensuite sur "*Add roles and features*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6f9e043a-b92d-49fd-91b9-39680ba1a1dd)

Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6a0c3cf2-1484-478c-a9f0-aedcfc2f7fc5)

Laissez cochée la première option et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/11d31308-a476-423f-91b2-685d2e29f4c6)

Laissez cochée  la première case et assurez vous que le serveur avec l'IP que vous avez définie soit sélectionné. Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/da20a4ae-0d7f-4298-9939-336ada69f21a)

Cochez les rôles suivants :
- Active Directory Domain Service
- DNS
- DHCP
- File Sharing

Une fenêtre s'ouvrira à chaque fois que vous cliquerez sur la case, cliquez à chaque fois sur "*Add feature*" Pour "*File and Storage Service*", appuyez sur le triangle pour dérouler les service et une deuxième fois pour "*File and iSCI Services*" et cochez "*File Server*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7355386d-7323-424f-9756-94fd8181e2f5)

Vous devriez avoir tout ça de coché (*cliquez sur "Next" ensuite*) : 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/243c166b-ad98-417d-b977-d247cfbef024)

Pour les fenêtres "*Select Features*", "*Active Directory Domain Services*", "*DNS Server*" et "*DHCP Server*" cliquez toujours sur "*Next*". Et pour la fenêtre "*Confirmation*" cliquez sur "*Install*". 
Une fois l'installation finie, on va promouvoir le serveur en tant que **Domain Controller**, cliquez sur le lien "*Promote this server to a domain controller*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0eef4a70-ef60-4fdb-81cb-8e7a65ad181e)

Pour l'onglet "*Deployment configuration*", cochez "*Add a new forest*" et dans "*Root domain name*", mettez un nom de domaine valide. Cliquez ensuite sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6654d366-24a8-425c-a031-72662b359a8e)

Sur la fenêtre suivante, configurez un mot de passe et cliquez sur "*Next*". Cliquez aussi sur "*Next*" pour les fenêtre "*DNS Options*", "*Additional Options*", "*Paths*", "*Review Options*" et cliquez sur "*Install*" pour la fenêtre "*Prerequisites Check*". Le serveur devrait redémarré. 

Après son redémarrage, connectez vous et ouvre l'invite de commande et tapez la commande `dcdiag`.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a86867b5-6a35-49bb-8c4f-d91fe4cbc6a1)

Votre serveur devrait avoir réussi quelques tests :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7d572f6f-18e8-4be3-917b-83e17d15dabc)

Tapez cette fois la commande `dcdiag /test:DNS`, vous devriez avoir ce résultat :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c2d05af9-db44-49b4-9b6e-889c102f88bc)

Il est possible de désormais d'accéder aux consoles de vos services via l'application "*Server Manager*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e28cafc7-787f-4304-bebf-04fcbebc0c4d)
</details>

## Création des clients
<details>
<summary>Création des clients</summary>

Retournez sur le menu des machines virtuelles sur et cliquez sur "*Create/Register a VM*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/11ef36af-c176-4317-b4ee-e829d97402bc)

Cliquez sur "*Next*". Pour "*Guest OS family*", sélectionnez "*Linux*". Et "*Guest OS version*" mettez *"Ubuntu Linux (64-bit)*". Ne touchez pas à "*Compatibility*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/da2357cd-d956-4100-af9a-2a059c4a50fd)

Pour le stockage, sélectionnez le même que la VM Windows Server.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4eb22992-4408-4e21-a804-92255b825468)

Pour "*Customize Settings*", scrollez jusqu'à "*CD/DVD Drive 1*" et changez "*Host Device*" en "*Datastore ISO file*" et cliquez sur "*Browse*". Sélectionnez le stockage des ISOs, sélectionnez l'ISO d'ubuntu et cliquez sur "*Select*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/96965093-b8e4-4cb1-94aa-55abd4815a27)

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f3186c5f-28ec-429e-bec3-921384221ea9)

Cliquez sur "*Next*" et ensuite sur "*Finish*". De retour sur le menu des VMs, sélectionnez la nouvelle VM et cliquez sur "*Power ON*". Cliquez ensuite sur le petit pingouin pour ouvir la VM en grand écran.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/38bc31f3-e854-4f65-9309-8f206aa438b6)

Sélectionnez la langue et appuyez sur `Enter`

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/1885bc1f-ca05-4ddf-899e-7de251e6a25b)

Sélectionnez votre clavier et appuyez sur `Enter` une fois "*Terminé*" sélectionné.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a9b29ef6-3a59-46bf-b21d-bbed85cb07db)

Laissez coché "*Unbuntu Server*" et cliquez sur "*Terminé*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e6334d04-29e4-42cb-9a6f-d434dc98dc19)

Éteignez la machine virtuelle via le bouton "*Power Off*". On va en créer une autre, cliquez sur "*Create/Register VM*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/13e13a40-244b-4452-b9da-363c99ea7705)

Sélectionnez "*Create a new virtual machine*" et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/73968c38-01ac-4550-b95f-785138bdd651)

Pour "*Guest OS family*", sélectionnez "*Windows*". Pour "*Guest OS version*", sélectionnez "*Microsoft Windows Server 2022 (64-bit)*". Cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/be3c983d-4ffc-4729-bb1e-971ce148b6da)

Sélectionnez le stockage des VM et cliquez sur "*Next*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/fb37aa64-c3ba-4903-bc17-dcdee0f05cf5)

Définissez 2 GB de RAM ainsi que que 40GB d'espace de stockage

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/340488ae-e6d4-4394-bddd-991a48ce3ea4)

Scrollez jusqu'à "*CD/DVD Drive 1*" et dépliez le menu. Changez "*Host Device*" par "*Datastore ISO file*" et cliquez sur "*Browse*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b45707fd-41dd-4fdd-8536-21da487bb9d0)

Sélectionnez le datastore ISO et sélectionnez le fichier "*SERVER_EVAL_x64FRE_en-us.iso*" et cliquez sur "*Select*". Cliquez ensuite sur "*Next*", puis sur "*Finish*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/9c37317e-038f-46e5-9985-eba2e077bc89)
</details>

## Questions complémentaires 

<details>
<summary><b>Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?</b></summary><br>
Une Organizational Unit (OU) est une composante essentielle d'un annuaire, particulièrement dans le contexte d'Active Directory de Microsoft. Il s'agit d'une structure organisationnelle qui permet de regrouper et de gérer des objets tels que des utilisateurs, des ordinateurs, des groupes, et d'autres ressources au sein d'un domaine ou d'une forêt Active Directory. Les OUs servent à organiser ces objets de manière logique en créant une hiérarchie qui simplifie leur gestion, que ce soit par service, département, emplacement géographique, ou tout autre critère pertinent. De plus, les OUs permettent de définir des stratégies de groupe (GPO) spécifiques pour les objets qu'elles contiennent.
</details>
<details>
<summary> <b>2. Qu’est-ce qu’une GPO? A quoi ça sert?</summary><br>
Une Group Policy Object (GPO) est un outil de gestion dans les environnements Windows. Elle permet de configurer des paramètres et des préférences de sécurité pour les utilisateurs et les ordinateurs qui font partie d'un domaine géré par Active Directory. Les GPO permettent de définir diverses règles, telles que des politiques de sécurité, des paramètres de gestion des mots de passe, des autorisations d'accès, des règles de pare-feu, des configurations pour le bureau à distance, et bien d'autres encore. L'objectif des GPO est de simplifier la gestion des systèmes en garantissant que tous les utilisateurs et ordinateurs suivent les mêmes règles et configurations, assurant ainsi une uniformité dans l'environnement informatique.
</details>

<details>
<summary>
<b>3. A) Dans les User Groups, quelle est la différence entre un Security Group et un Distribution group?
</summary><br>
Il existe trois types de scopes pour les Security Groups dans Active Directory : Local, Global et Universal.

Local Scope (Scope local) : Les groupes de sécurité de scope local sont destinés à un usage uniquement dans le domaine où ils ont été créés. Ils sont utiles pour gérer des autorisations locales sur des ressources spécifiques dans ce domaine particulier.

Global Scope (Scope global) : Les groupes de sécurité de scope global sont conçus pour gérer des autorisations à l'échelle de toute la forêt Active Directory. Ils peuvent être utilisés dans n'importe quel domaine au sein de cette forêt, ce qui les rend plus polyvalents.

Universal Scope (Scope universel) : Les groupes de sécurité de scope universel sont encore plus étendus. Ils sont conçus pour gérer des autorisations à l'échelle de toute la forêt, quelle que soit la forêt à laquelle ils appartiennent. Ils peuvent être utilisés dans n'importe quel domaine de n'importe quelle forêt d'Active Directory.
</details>
<details>
<summary>
<b>3. B) Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?
</summary><br>
Le choix du type de groupe dépend de la portée des autorisations dont vous avez besoin et de la structure de votre organisation. En résumé, les groupes de scope local sont limités à un seul domaine, les groupes de scope global sont valables pour toute la forêt, et les groupes de scope universel s'étendent même au-delà de votre forêt, si nécessaire.
</details>
