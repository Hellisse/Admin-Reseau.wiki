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

On va nommer ce groupe "**HR**", car on imagine que c'est ce département qui devra créer/supprimer des utilisateurs. Cliquez sur "*Ok*", on a pas besoin de modifier les autres options.

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/c8bdd158-22b8-4d59-bca3-2747cfdf6bed)

On va, maintenant, ajouter un utilisateur à ce groupe afin de vérifier que cela fonctionne. Cliquez sur "*utilisateurs*" (*on a déjà un utilisateur où on est sûr qu'il soit fonctionnel dedans*) et faites un clique droit sur un utilisateur, cliquez sur "*Add to a group*"

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/91a0a728-c477-41e0-a6da-dd1670d159c2)

Dans le nouveau panel, dans le champ entrez "*HR*", par mesure de sécurité, cliquez sur "*Checn Names*" afin d'être sûr que nous ajoutons au bon groupe. Si le nom est bien souligné, cliquez sur "*OK*".

![image](https://github.com/Hellisse/Admin-Reseau/assets/67206102/76f8c1c6-d6e5-4dc9-bcbe-4f169a40a94a)


