# Table des matière : 
- installation de ESXi 
- Configuration dans VMWare
- Configuration de ESXi
- Création des VM centos

# Installation de l'hyperviseur ESXi 
Vous trouverez tous les ISO nécessaire dans le repo gitub de ce wiki.

1) Tous d'abord, créez une nouvelle VM depuis VMWare et choisiez l'ISO ESXi.

2) Une fois l'installation de ESXi terminer, rendez-vous sur votre navigateur à l'adresse fournie depuis ESXi afin d'atteindre ESXi Host Client.

3) Connectez-vous avec le login :ROOT: et le mot de passe introduit lors de l'installation de ESXi.

# Configuration dans VMWare
Une fois la VM démarré, il faudra créer de l'espace de stockage suplémentaire afin de pouvoir installer nos diférentes VM centos.

Pour se faire : 
- rendez vous dans paramètre de votre VM (la VM ne doit pas forcément être éteinte).
- Une fois dans les Settings, vous devez ajouter un disque de 48Gb minimum pour chaque VM (en locurence ici, on va en installer 3)
<details><summary>Voir les images pour vous aidez</summary>

![image](https://github.com/Ditch04/Admin3T/assets/93133032/6ee3df6e-7d11-46f4-bfa3-b3d7b70d914f)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/958fb051-427b-4088-bb52-fe5bc9948fb0)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/073248e3-f83b-4b76-b4ee-609d460fbcf2)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/13f27540-b49e-49f1-8c74-bdf97694ff1f)
</details>

# Configuration de ESXi
Avant de créer nos VM centos, nous devons maintenant faire 2 choses : 
1. Ajouter l'iso centos à ESXi.
   * cliquez sur "Datastore browser"
   * ensuite sur "Upload" et allez chercher l'iso sur votre disque.
   * Vous devriez voir l'iso apparaitre en refreshant la page.

   <details><summary>Voir les images pour vous aidez</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/bb4c6b3b-dbd9-48cc-bd14-0f184e5c7326)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/9c4f8fbe-768e-4e21-9678-988e70f5f1c5)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/67927e59-4b50-48b9-9869-600001c1abc7)

   Notez qu'ici nous avons créez un dossier "ISO" avant de l'importer mais cela n'est pas nécéssaire.
   </details>

2. Créer du datastore pour chaque VM souhaité.
