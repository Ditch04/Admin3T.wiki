# Gestion de l'Active Directory

### Dylan Feron && Loïc Dero

## Création des Organizational Units

1. Dans le server manager de votre Windows Server, ouvrez le menu `Tools` se trouvant en haut à droite de l'écran et sélectionnez `Active Directory Users and Computer`. Vous allez y gérer les objets de l'Active Directory, à savoir les utilisateurs, groupes et machines. 

   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image1](https://github.com/Ditch04/Admin3T/assets/119525664/1fcf6bd2-604b-4cf2-9c29-52a158a16e86)
   </details>

2. A la racine de votre domaine, vous trouverez les conteneurs déjà présents. Vous allez créez trois _Organizational Units (OU)_ 
   - utilisateurs
   - groupes
   - ordinateurs

   Pour ce faire, faites un clic droit dans la zone de la racine de votre racine, sélectionnez ensuite `New`, puis `Organizational Unit`.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image2](https://github.com/Ditch04/Admin3T/assets/119525664/c8e76b62-9f52-4be7-ae3f-a836175de868)
   </details>

   <details><summary>Si vous avez correctement procédé aux opérations, vous devriez voir ceci :</summary>

   ![image3](https://github.com/Ditch04/Admin3T/assets/119525664/84e81d44-ce0a-490e-867c-f532a4ca33fd)
   </details>

3. Accédez à l'OU `Utilisateurs`, vous allez y créer un nouvel utilisateur. A l'aide d'un clic droit dans la zone blanche, sélectionnez `New` puis `User`.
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

