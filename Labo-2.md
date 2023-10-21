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

Il vous demandera un nom d'utilisateur et un mot de passe. Pour le nom d'utilisateur mettes votre matricule sous la forme `HE******` et fiez vous au fichier Excel pour savoir votre mot de passe. Cliquez ensuite sur "*OK*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/1711925b-043d-48e1-bd43-579e8e4ce674)

La fenêtre devrait se fermer une fois que vous êtes connecté. Nous avons fini de configurer le VPN.
</details>

## Se connecter à ESXi :
<details>
<summary>Se connecter à ESXi</summary>
Rendez-vous maintenant à l'adresse [`https://172.31.201.50/`](https://172.31.201.50/)
</details>





