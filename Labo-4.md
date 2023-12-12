Dans ce TP on va faire en sorte qu'un utilisateur puisse créer et supprimer des utilisateurs automatiquement sans devoir nos demander de le faire.
Il est important d'avoir fait donc les scripts du TP 3, car c'est ceux-là que nous allons utiliser.

## File sharing :
<details>
<summary>File sharing </summary>

Dans cette étape, on va faire en sorte de pouvoir partager des fichiers à un utilisateur n'ayant pas accès à l'active directory.
Rendez-vous dans le server manager et cliquez sur "*Tools*" et sélectionner "*Active Directory Users and Computers*" :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e9d60002-00eb-4d06-b813-90f8c95c5d19)

On va maintenant créer un nouveau groupe de sécurité afin de grouper les utilisateurs qui auront accès à la ressource. Cliquez sur le nom de votre domaine, puis sur "*New*" et sur "*Group*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/7d5a010d-966d-4f37-8127-d63f18fca7ba)

On va nommer ce groupe "**HR**", car on imagine que c'est ce département qui devra créer/supprimer des utilisateurs. Cliquez sur "*Ok*", on a pas besoin de modifier les autres options (*assurez vous que "sécurity" soit bien coché*).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c8bdd158-22b8-4d59-bca3-2747cfdf6bed)

On va, maintenant, ajouter un utilisateur à ce groupe afin de vérifier que cela fonctionne. Cliquez sur "*utilisateurs*" (*on a déjà un utilisateur où on est sûr qu'il soit fonctionnel dedans*) et faites un clique droit sur un utilisateur, cliquez sur "*Add to a group*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/91a0a728-c477-41e0-a6da-dd1670d159c2)

Dans le nouveau panel, dans le champ entrez "*HR*", par mesure de sécurité, cliquez sur "*Checn Names*" afin d'être sûr que nous ajoutons au bon groupe. Si le nom est bien souligné, cliquez sur "*OK*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/76f8c1c6-d6e5-4dc9-bcbe-4f169a40a94a)

Rendez-vous maintenant dans l'explorateur de fichier et créer un dossier. Ce sera là notre dossier partagé, créez donc où bon vous semble et nommez le comme vous voulez aussi. De mon côté, je vais garder le dossier où j'avais déjà stocké mes fichiers `.csv.` afin de ne pas modifier les scripts.

On va maintenant activer le partage. Faites un clique droit sur votre nouveau dossier et cliquez sur "*Properties*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/0929889d-6b08-4cb2-bd9d-41c5e49ddccd)

Dans ce nouveau menu, allez dans l'onglet "*Share*" et cliquez sur le bouton "*Share*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/cd6dafa2-3caf-4d5a-99d1-5f8746d75c3a)

Le nouveau panel vous permet d'ajouter des permissions lectures/écritures à des utilisateurs ou des groupes. C'est parfait, c'est ce que nous voulons. Tapez le nom du groupe des RH (*donc "HR"*) et cliquez sur "*Add*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/f22d80ad-ec4e-4172-8523-a66e880f1169)

Maintenant, que notre groupe a été ajouté, on va éditer ses permissions sur le dossier. Cliquez sur "*Read*" (*qui sont ses permissions actuelles*"). On va sélectionner "*Read/write*", car on veut que les HR puissent moifier les fichiers `.csv` qui sont utilisés pour les scripts d'ajout/suppression d'utilisateur. Cliquez ensuite sur "*Share*". 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/98055f66-3836-4825-8334-547dc82dca68)

Le nouveau panel nous montre comment accéder à notre dossier, notez bien le lien. De mon côté c'est : `\\WIN-DOV0S48OCV6\Scripts`. Une fois que vous avez noté, vous pouvez cliquer sur "*Done*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/86a9a655-fbd9-4479-b562-392ad29ac191)

Si vous avez créer un nouveau dossier, glissez vos fichiers `.csv` dans le dossier et changez dans les scripts, la location des `.csv`.
</details>

## Partage réseau automatique
<details>
<summary>Partage réseau automatique</summary>

On va, maintenant, faire en sorte que lorsqu'un utilisateur (*du groupe "HR"*) se connecte le partage de réseau se fasse automatiquement.
Pour se faire on va devoir créer une Organizational Unit et mettre notre groupe "*HR*" et appliquer une Group Policy Object à cette OU.

Retournez dans le "*Server Manager*". Cliquez sur "*Tools*" et ensuite sur "*Active Directory Users and Computers*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/b2b7bbfb-d156-49d1-a987-dfc424751738)

On va maintenant créer une nouvelle OU. Faites un clique droit sur le suffix du domaine, cliquez sur "*New*" et puis sur "*Organizational Unit*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ec88c0b2-8ed0-45dd-ad5a-4b1f62753e01)

Le nouveau panel nous permet de la nommer, pour plus de faciliter on va la nommer "*HR-OU*". Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/94b727fc-aea4-4df8-9f33-f15d315fade3)

On va maintenant ajouter le groupe "*HR*" dans la OU "*HR-OU*". Cliquez sur le suffixe de votre domaine pour afficher les groupes et déplacer (*via un grab-and-drop*) le group dans l'OU.
Il devrait maintenant se trouver dans l'OU lorsque vous cliquez dessus.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/9764cc6e-ce32-426c-9606-9f141b392fbc)

On va aussi ajouter l'utilisateur dont nous voulons donner l'accès au disque réseau. Il faudra faire de même pour tous les utilisateurs à qui vous voulez donner accès à la ressources, car il n'est pas possible de directement donner accès à une GPO à un groupe, elle ne peut être appliquée qu'à des utilisateurs/ordinateurs.
Allez dans l'onget "*Users*" et repérez l'utilisateur à qui vous voulez donner l'accès. Faites un clique droit dessus et et cliquez sur "*Move ...*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/14b7bd9e-81f8-46e6-9a73-03bb17830b34)

Sélectionner l'OU "*HR-OU*" et cliquez sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a26b7774-cf3f-42b4-a52f-49c0a05b14ce)

On peut maintenant fermer ce menu et retournez sur le server manager. On va créer la GPO pour créer automatiquement le disque réseau.
Cliquez sur "*Tools*" et ensuite sur "*Group Policy Management*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6545def5-2cf9-4b3b-8f97-81fb03a8db4e)

Déroulez les menus "*Forest: <votre domaine>*"*", "*Domains*", votre domaine et normalement vous devriez voir votre OU "*HR-OU*" et cliquez sur "*Create new GPO in this domain, and Link it here ...*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/bd5ded47-33c3-40f4-a188-f0215c753448)

Le nouveau panel vous permet de donner votre GPO, on va la nommer "*HR OU Network Share*". Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/25af72f0-e04e-473f-a092-1dc5dff3844b)

Votre GPO devrait mainteant apparaître, faites un clique droit dessus et cliquez sur "*Edit*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/a0ba776b-d6b0-4635-8845-50413611f37e)

Dans ce nouveau menu, déroulez les menus "*User configuration*", "*Preferences*", "*Windows Settings*" et cliquez sur "*Drive Maps*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/036c1a9e-ac1b-470b-ab1d-a0aefd17261d)

Dans le nouveau menu bleu, faires un clique droit, cliquez sur "*New*" et sur "*Mapped Drive*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/18f52d17-5c9c-4bdf-b525-22235b8bf20a)

Dans le nouveau panel :
- dans le champ "*location*", mettez le lien vers le disque réseau que vous avez obtenu précédemment (*donc pour moi `\\WIN-DOV0S48OCV6\Scripts`*).
- dans "*Drive Letter*", laissez cochée "*Use*" et choisez une lettre de votre choix.
Cliquez sur "**Apply*" et allez dans l'onglet "*Common*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e9acdf21-4f37-45cb-bc01-f93685dc95af)

Cochez les 2 options suivantes :
- "*Run if logged-on user's security context (user policy option)*"
- "*Item-level targetting*"
Dans le but d'appliquer cette GPO quand l'utilisateur se connecte. Cliquez ensuite sur "*Targetting ...*". C'est dans ce nouveau menu où nous allons faire en sorte que seulement les utilisateurs dans le groupe "*HR*" auront un disque réseau.
Si nous ne mettons pas cette règle, tous les utilisateurs de l'OU verront le disque, mais seuls-ceux dans le groupe pourront l'ouvrir/modifier ([voir partage réseau](https://github.com/Hellisse/Admin-Reseau/wiki/Labo-4#file-sharing-)).

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c36fb432-f572-4d5b-8696-04bdc17e21f1)

Dans le nouveau menu cliquez sur "*New Item*" et sur "*Security Group*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/4d816076-a09f-463b-89c1-a1ec38abc3e5)

Dans le champ "*Group*" écrivez le nom du groupe des ressources humaines, donc pour nous "*HR*". Cliquez ensuite sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/ef1352d9-3a62-4c73-95bf-e9d538e23d47)

Cliquez ensuite sur "*Apply*" et puis sur "*Ok*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/96fa007d-0786-4636-9763-9bafc7a9a8f8)

Nous avons maintenant configurer la création automatique du disque réseau. Il est temps de tester ça !
Connectez-vous avec à la session de l'utilisateur dont nous avons donné les accès.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/9668f517-f706-4148-8035-14acb2aff89b)

Ouvrez l'explorateur de fichier et allez dans "*This PC*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/6abaaa9e-d4b4-41eb-a8b7-6c0adcaa72a6)

Vous devrez trouver le nouveau disque réseau : 

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/e14d1625-395b-4caa-b137-acbdd161c6e5)

Si vous essayez d'y entrer, vous devriez voir les fichiers `.csv` et il vous aurez la possibilité de les éditer :

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/d9c23f47-fa18-4edb-a258-f86b77267713)

</details>

## Lancement des scripts :
<details>
<summary>Lancement des scripts</summary>

Maintenant qu'il est possible pour un membre des ressources humaines d'éditer les données des scripts, il faut qu'ils soient lancés automatiquement toutes les heures. 
Normalement, cette étape est déjà réalisé si vous avez utiliser le répertoire utilisé à l'étape [Scripting](https://github.com/Hellisse/Admin-Reseau/wiki/LABO-3#scripting-) et [Création des tâches](https://github.com/Hellisse/Admin-Reseau/wiki/LABO-3#cr%C3%A9ation-des-t%C3%A2ches-) comme répertoire pour votre réseau.

