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

Allez dans l'onglet "*utilisateurs*" et faites un clique droit sur l'utilisateur que vous avez créé, et appuyez sur "*Properties*".


On va, maintenant, vérifier que nous pouvons nous connecter avec les infos administrateurs du serveur sur le poste client. Fermez la session (s'il y en une d'ouverte) sur le poste client