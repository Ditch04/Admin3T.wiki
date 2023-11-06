# Labo 1 : Découverte d'ESXi

### Loïc Dero & Dylan Feron

## Table des matières : 
- [Installation de ESXi](#Installation-de-lhyperviseur-ESXi)
- [Configuration dans VMWare](#Configuration-dans-VMWare)
- [Configuration de ESXi](#Configuration-de-ESXi)
- [Création des VM CentOS](#Création-des-VM-CentOS)
- [Configuration de la VM CentOs](#Configuration-de-la-VM-CentOs)

## Installation de l'hyperviseur ESXi 
Vous trouverez tous les ISO nécessaire [ici](https://wetransfer.com/downloads/eb54e132cb919926094cd4e368cac93720231007155849/eb5647).

1) Tout d'abord, créez une nouvelle VM depuis VMWare et choisissez l'ISO ESXi.

2) Une fois l'installation de ESXi terminée, rendez-vous sur votre navigateur à l'adresse fournie depuis ESXi afin d'atteindre ESXi Host Client.

3) Connectez-vous avec le login `ROOT` et le mot de passe introduit lors de l'installation de ESXi.

## Configuration dans VMWare
Une fois la VM démarrée, il faudra créer de l'espace de stockage supplémentaire afin de pouvoir installer nos différentes VM CentOs.

Pour se faire : 
- rendez vous dans les paramètres de votre VM (la VM ne doit pas forcément être éteinte).
- Une fois dans les paramètres, vous devez ajouter un disque de 48Gb minimum pour chaque VM (en l'occurence ici, on va en installer 3)
<details><summary>Voir les images pour vous aider</summary>

![image](https://github.com/Ditch04/Admin3T/assets/93133032/6ee3df6e-7d11-46f4-bfa3-b3d7b70d914f)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/958fb051-427b-4088-bb52-fe5bc9948fb0)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/073248e3-f83b-4b76-b4ee-609d460fbcf2)
![image](https://github.com/Ditch04/Admin3T/assets/93133032/13f27540-b49e-49f1-8c74-bdf97694ff1f)
</details>


## Configuration de ESXi
Avant de créer nos VM CentOs, nous devons faire 2 choses : 
1. Ajouter l'iso CentOs à ESXi.
   * cliquez sur `Datastore browser`
   * ensuite cliquez sur `Upload` et allez chercher l'iso sur votre disque.
   * Vous devriez voir l'iso apparaitre en rafraîchissant la page.

   <details><summary>Voir les images pour vous aidez</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/bb4c6b3b-dbd9-48cc-bd14-0f184e5c7326)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/9c4f8fbe-768e-4e21-9678-988e70f5f1c5)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/67927e59-4b50-48b9-9869-600001c1abc7)

   Notez qu'ici, nous avons créé un dossier "ISO" avant de l'importer mais cela n'est pas indispensable.
   </details>

2. Créer du datastore pour chaque VM souhaitée.
   * Toujours dans `Storage`, cliquez sur `New Datastore`
   * Choisissez un de vos disque que vous avez ajouté dans VM Ware 
   * Les disques seront visibles depuis le menu `Storage`

   <details><summary>Voir les images pour vous aidez</summary>
   
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/3650a8dd-899b-45aa-b6d1-2b71342c277f)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/576d4e67-a457-4e3a-9618-78a15814fd92)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/555ae941-66b0-483e-8302-471b2e78dd35)
   </details>

## Création des VM centOs
Pour la création des VM CentOs, il vous faudra vous rendre dans le menu `Virtual Machines`: 
* cliquez sur le bouton `Create /Register VM`
* Choisissez le nom de votre VM et les OS de préférence (ici CentOs)
* Choisissez le stockage que vous avez créé pour la VM en question
* Ensuite, moment crucial, vous devez aller lui donner l'iso de CentOs.
   * Allez dans les options de `cd/DVD Drive 1` et choisissez `Datastore ISO file`
   * Enfin, sélectionnez votre ISO dans votre datastore.
* Enfin, cliquez sur `FINISH`
   <details><summary>Voir les images pour vous aidez</summary>
   
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/971dae0c-0934-45a9-ab6b-03055972b027)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/e930353a-35f4-4fbe-820b-f26d257451f5)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/546418c4-2745-49e2-a1f4-95958595e62a)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/c3d5b05b-2251-4b28-8df5-2ba038399788)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/5f860781-21d8-4185-bd3d-31d044119185)
   </details>

## Configuration de la VM CentOs
Une fois la VM créée, vous pouvez la lancer et configurer les points suivants : 
* Tout d'abord, choisissez la langue
* Ensuite, définissez le disque d'installation du système.
* Enfin, créez un mot de passe pour le mode `root` (administrateur)
   <details><summary>Voir les images pour vous aidez</summary> 

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/f50e937a-c023-4787-9252-515acb224329)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/c21d21fc-fa20-476d-931b-abc59bd19b3d)
   </details>


# Labo 2 : Installation Windows Server 

## Table des matières : 


## Accès à l'ESXi
Pour commencer, accédez à l'interface de gestion de votre ESXi 

## Configuration réseau de l'ESXi

