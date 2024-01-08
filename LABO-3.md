# Active Directory

> Auteurs : Dylan Feron && Loïc Dero

## Pour la résolution des problèmes sur l'ESXi : 
[Cliquez ici pour avoir la démarche à suivre.](https://github.com/Ditch04/Admin3T/wiki/R%C3%A9solution-des-probl%C3%A8mes-ESXi)

## Création des Organizational Units

1. Dans le server manager de votre Windows Server, ouvrez le menu `Tools` se trouvant en haut à droite de l'écran et sélectionnez `Active Directory Users and Computer`. Vous allez y gérer les objets de l'Active Directory, à savoir les utilisateurs, groupes et machines. 

   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image1](https://github.com/Ditch04/Admin3T/assets/119525664/1fcf6bd2-604b-4cf2-9c29-52a158a16e86)
   </details>

2. A la racine de votre domaine, vous trouverez les conteneurs déjà présents. Vous allez créez trois _Organizational Units (OU)_ 
   - utilisateurs
   - groupes
   - ordinateurs

   Pour ce faire, faites un [clic droit](https://www.youtube.com/watch?v=hBkYPwdO7Rk) dans la zone de la racine de votre racine, sélectionnez ensuite `New`, puis `Organizational Unit`.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image2](https://github.com/Ditch04/Admin3T/assets/119525664/c8e76b62-9f52-4be7-ae3f-a836175de868)
   </details>

   <details><summary>Si vous avez correctement procédé aux opérations, vous devriez voir ceci :</summary>

   ![image3](https://github.com/Ditch04/Admin3T/assets/119525664/84e81d44-ce0a-490e-867c-f532a4ca33fd)
   </details>

3. Accédez à l'OU `Utilisateurs`, vous allez y créer un nouvel utilisateur. A l'aide d'un clic droit dans le champs libre, sélectionnez `New` puis `User`.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image4](https://github.com/Ditch04/Admin3T/assets/119525664/d23795e1-ad99-4990-8c43-3b31d03f7897)
   </details>

   Renseignez les informations de votre nouvel utilisateur en remplissant les champs nécessaires. 
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image5](https://github.com/Ditch04/Admin3T/assets/119525664/abd994f1-11d6-4769-8375-2e8f454cf619)
   ![image6](https://github.com/Ditch04/Admin3T/assets/119525664/46ecb896-53c9-4ab7-94ae-23ece5407345)
   ![image7](https://github.com/Ditch04/Admin3T/assets/119525664/89bfb878-0552-421d-ae15-958d8e687b1a)
   </details>

4. Accédez à l'OU `Groupes` cette fois, vous allez y créer un nouveau groupe. Toujours à l'aide d'un clic droit, sélectionnez `New` puis `Group`. Renseignez ensuite le nom du groupe.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image8](https://github.com/Ditch04/Admin3T/assets/119525664/de0537d5-8f19-4777-b8c1-0508a28da6fd)
   ![image9](https://github.com/Ditch04/Admin3T/assets/119525664/62ef7518-5509-4403-ae3d-df7f61479767)
   </details>

5. Vous allez maintenant ajouter l'utilisateur que vous avez créé, dans le groupe nouvellement créé. Pour cela, faites un clic droit sur votre utilisateur, et cliquez sur `Add to a group...`. Localisez ensuite l'OU _"Groupes"_ et dans la zone _“enter the object names to select”_, renseignez le nom du groupe que vous avez créé précédemment. 
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image10](https://github.com/Ditch04/Admin3T/assets/119525664/29cb2791-f86d-4725-83fe-50f2524fa961)
   ![image11](https://github.com/Ditch04/Admin3T/assets/119525664/be4a2963-f9ef-46ee-a6fc-4abd117039d7)
   ![image12](https://github.com/Ditch04/Admin3T/assets/119525664/c7513874-029c-417d-b93b-130cba94955d)
   </details>

   <details><summary>Si vous avez bien procédé, vous devriez avoir un message confirmant l'ajout de votre utilisateur au groupe.</summary>

   ![image13](https://github.com/Ditch04/Admin3T/assets/119525664/30149c76-66fd-407f-8cc8-f08c101264a5)
   </summary>


6. Vous allez maintenant joindre votre Windows Client au domaine. Pour ce faire : 
   * accédez au panneau de configuration de votre Client Windows. 
   * Cliquez ensuite sur `System and Security` puis sur `System`, scrollez tout en as de la page et dans les _related settings_, cliquez sur `Rename this PC (advanced)`. 
   * Un nouvel onglet s'ouvre, cliquez sur le bouton `Change` pour lui renseigner le domaine. 
   * Donnez un nom à votre ordinateur et sélectionnez Member of `Domain`, renseignez-y le nom du domaine. 
   * Cliquez sur OK, un onglet s'ouvre, vous devrez y renseigner un user qui a les droits ainsi que son mot de passe. 
   * Votre machine va ensuite redémarrer pour appliquer ces changements. 
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image14](https://github.com/Ditch04/Admin3T/assets/119525664/1fd86049-60b8-4fe7-8ef8-c38886ce2a19)
   ![image15](https://github.com/Ditch04/Admin3T/assets/119525664/409bec09-da41-4e5e-bccd-e57412ba80b1)
   ![image16](https://github.com/Ditch04/Admin3T/assets/119525664/58c56f90-e6de-44bc-b7ea-d08fe4e191ca)
   ![image17](https://github.com/Ditch04/Admin3T/assets/119525664/ae6ddfc7-73dd-494f-af2d-a80306f096c2)
   ![image18](https://github.com/Ditch04/Admin3T/assets/119525664/bf517346-886b-4bdf-b732-1e8f0f48969a)
   ![image19](https://github.com/Ditch04/Admin3T/assets/119525664/986ecaa9-c315-4781-bbc4-77101da3a041)
   ![image20](https://github.com/Ditch04/Admin3T/assets/119525664/4b1bb5d0-ebc8-4e50-993c-2f16507905be)
   </details>

   Vous devriez maintenant retrouver votre machine dans la console ADUC de votre Windows Server. Elle se trouve dans le Container `Computers`. Déplacez-la dans l'OU créée précédemment : `Ordinateurs`. Clic droit sur la machine, cliquez sur `Move` et sélectionnez l'OU `Ordinateurs` dans l'onglet qui s'ouvre. 
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image21](https://github.com/Ditch04/Admin3T/assets/119525664/c88053af-0829-4703-8011-c3329e772060)
   ![image23](https://github.com/Ditch04/Admin3T/assets/119525664/7970d041-1687-4252-8f12-6bb3136aa49a)
   ![image24](https://github.com/Ditch04/Admin3T/assets/119525664/2d2aab85-59cb-4f71-9b7e-f0796762285c)
   </details>

   <details><summary>Si vous avez procédé correctement, votre machine se trouve dans l'OU `Ordinateurs`.</summary>
   
   ![image25](https://github.com/Ditch04/Admin3T/assets/119525664/8652fdc4-1267-4f7e-8fe6-473a50d68946)
   </details>

   Vérifiez maintenant que vous pouvez vous connecter sur le poste client avec votre compte d'administrateur de domaine. 


## Gestion de domaine

Vous allez maintenant définir quelques règles qui vont s'appliquer à tout le domaine en créant une Group Policy Object (GPO).

1. Vous allez tout d'abord créer une nouvelle Group Policy Object (GPO).
   * Sur votre Windows Server, accédez au menu `Group Policy Management` dans les Tools du Server Manager. 
   * Rendez-vous dans le "dossier" `Group Policy Object` se trouvant dans la racine de votre domaine 
   * Créez une nouvelle GPO : à l'aide d'un clic droit dans le champs libre, sélectionnez `New` et nommez votre nouvelle GPO
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image26](https://github.com/Ditch04/Admin3T/assets/119525664/f9fb7a06-c098-4d98-9289-207c019b0fe5)
   ![image27](https://github.com/Ditch04/Admin3T/assets/119525664/f789a005-f09c-44ca-a93f-ed58a9f4ba76)
   ![image28](https://github.com/Ditch04/Admin3T/assets/119525664/735f4574-2b46-4399-b571-2058cd0c92a0)
   </details>

2. Vous allez maintenant configurer cette GPO afin de rendre les paramètres NTP accessibles à toutes nouvelles machines.
   * Clic droit sur la nouvelle GPO > `Edit`
   * Accédez ensuite au dossier `Time Providers` se trouvant au chemin suivant : Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers
   * Sélectionnez `Enable Windows NTP Client`
   * Rendez ces paramètres `Enable` et confirmez en cliquant sur `Apply`
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image29](https://github.com/Ditch04/Admin3T/assets/119525664/859e0d41-7d45-4b85-a01e-55b2a0d967d5)
   ![image30](https://github.com/Ditch04/Admin3T/assets/119525664/02f3773b-a4fc-4dfd-afb2-14f73a897cdd)  
   ![image31](https://github.com/Ditch04/Admin3T/assets/119525664/863ce3ee-c239-4311-ad46-4613f908e16b)
   </details>

3. Toujours dans la configuration de cette GPO, vous allez définir une politique de complexité des mots de passe. 
   * Accédez au dossier `Password Policy` se trouvant suivant ce chemin : Policies > Windows Settings > Security Settings > Account Policies > Password Policy
   * Cliquez sur `Password must meet complexity requirements`
   * Sélectionnez `Enabled`
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image32](https://github.com/Ditch04/Admin3T/assets/119525664/325868b2-2831-4e2c-b3d1-54b606956f9d)
   ![image32](https://github.com/Ditch04/Admin3T/assets/119525664/113f7be3-c8f5-4692-91f4-2b8ad346b9cc)
   </details>


4. L'étape suivante consiste à rendre le Domain Controller et le poste client joignable en RDP depuis votre poste utilisateur personnel à travers le VPN. 

   * Dans l' OU `Ordinateurs`, créée précédemment dans l'AD, créez une nouvelle GPO à l'aide d'un clic droit dans le champs libre, nommez-la. 
   * Une fois créée, double cliquez dessus afin d'ouvrir le Group Policy Management Editor 
   * Accédez au dossier `Connections` : Computer configuration > Policy > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Client > Connections
   * Cliquez sur : `Allow users to connect remotely by using Remote Desktop Service`
   * Sélectionnez `Enabled`
   <details><summary>Cliquez pour voir les images d'aide</summary>
   
   ![image34](https://github.com/Ditch04/Admin3T/assets/119525664/25f78910-48ee-46b8-a302-476a0c56573b)
   ![image35](https://github.com/Ditch04/Admin3T/assets/119525664/0790f394-ec5c-459d-8605-eced2e5674c1)
   ![image36](https://github.com/Ditch04/Admin3T/assets/119525664/36fa7c89-5bb4-4b8a-abce-91794c208a06)
   ![image37](https://github.com/Ditch04/Admin3T/assets/119525664/1d10447e-d150-46b9-80d6-428b5f28d7d0)
   </details>

   Sur votre machine client Windows : 
   * Accédez à l'onglet `Remote Desktop` dans les paramètres 
   * Cliquez sur `Select Users that can remotely access this PC`
   * Ajoutez votre utilisateur perso (que vous avez créé dans l'OU 'Utilisateurs')

   <details><summary>Cliquez pour voir les images d'aide</summary>
   
   ![image38](https://github.com/Ditch04/Admin3T/assets/119525664/503a41dd-77df-43fc-8d30-b76ee61fab55)
   ![image39](https://github.com/Ditch04/Admin3T/assets/119525664/0960b6a6-f405-4bcc-8c6b-b2c34a771890)
   ![image40](https://github.com/Ditch04/Admin3T/assets/119525664/1426fd77-82c4-45d8-af41-56399e68e51e)
   ![image41](https://github.com/Ditch04/Admin3T/assets/119525664/38e23eac-d370-4699-b422-b78e28cf1003)
   </details> 

## Scripting 
- [Le script qui ajoute automatiquement (sur base d'un CSV) les Utilisateurs à l'Active Directory.](https://github.com/Ditch04/Admin3T/blob/main/addADUser.ps1)
- [Le script qui désactive automatiquement (sur base d'un CSV) des comptes utilisateurs de l'Active Directory.](https://github.com/Ditch04/Admin3T/blob/main/DisableADUser.ps1)
- [Le script qui débloque automatiquement les comptes utilisateurs ayant dépasser le nombre d'erreur autorisé.](https://github.com/Ditch04/Admin3T/blob/main/UnblockADUser.ps1)
- [Le script qui modifie automatiquement (sur base d'un CSV) les informations d'un utilisateur.](https://github.com/Ditch04/Admin3T/blob/main/ModifyADUser.ps1)

## Automatisation

1. Dans le `Task Scheduler` de votre Windows Server, vous allez créer une nouvelle tâche en cliquant sur `Create Task`.
2. Nommez cette nouvelle tâche, ici nous la nommons `Automatisation`. 
3. Dans l'onglet `Triggers`, cliquez sur le bouton `New` et dans les `Advanced settings`, cochez la case `Repeat task every` et sélectionnez `1 hour`. 
4. Dans l'onglet `Action`, cliquez sur `new` et sélectionnez l'action qui va être exécutée : ici `Start a program` et sélectionnez ensuite le script qui va être exécuté. 
5. Terminez l'opération en cliquant sur `OK` et entrez le mot de passe admin lorsque demandé. 


<details><summary>Cliquez pour voir les images d'aide</summary>

![50](https://github.com/Ditch04/Admin3T/assets/119525664/8cbd42be-a674-4aae-a31b-62840c0a868a)
![51](https://github.com/Ditch04/Admin3T/assets/119525664/cdbc40ce-cee0-4220-a519-bfcc2c2f40f4)
![52](https://github.com/Ditch04/Admin3T/assets/119525664/90e925a4-5c04-407a-9420-e8c97a120092)
![53](https://github.com/Ditch04/Admin3T/assets/119525664/696b1d3c-5c68-4bda-bb8a-85022ecb7b70)
![54](https://github.com/Ditch04/Admin3T/assets/119525664/2089b0dd-0f4e-495e-a6c1-7f11683aa4c9)
![55](https://github.com/Ditch04/Admin3T/assets/119525664/3001a9b0-5483-431d-9712-e0f05a3b2680)
![56](https://github.com/Ditch04/Admin3T/assets/119525664/76b7748a-7bc9-4f62-af79-9d5f4b111cc7)

</details>





