# Automatisation Active Directory 
## File sharing
### Creation du groupe "HR" :
- Pour cela, rendez-vous dans les GPO de votre Active Directory : `Active Directory Users and Computers`. Allez dans `Groupes` puis créez en un nouveau, nommé le `HR`. Sélectionnez `Global` dans le `Groupe scope` et selectionnez `Security` dans le `Groupe type`
   <details><summary>Cliquez pour voir les images d'aide</summary>
   <img width="1024" alt="1" src="https://github.com/Ditch04/Admin3T/assets/93133032/b9521460-452a-414d-afb1-25127c1f306c">

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/02d3b842-c6dc-433c-9e05-c076ea3c381a)

   </details>

- Créer ensuite un utilisateur test dans le groupe créé, cela nous servira à tester les nouvelles regles de ce groupe. 
   <details><summary>Cliquez pour voir les images d'aide</summary>
   <img width="1025" alt="2" src="https://github.com/Ditch04/Admin3T/assets/93133032/af011060-0a84-45d8-884d-6a2cc5b18197">
   <img width="1028" alt="3" src="https://github.com/Ditch04/Admin3T/assets/93133032/11587e2c-8392-4065-a014-4cac5dcc209a">


   </details>

- Afin de vérifier si l'utilisateur est bien dans le groupe `HR`, on double clic sur l'utilisateur et voir dans `Member of`, `HR` devrait apparaitre.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/dd6ba011-eb72-4146-8341-4ea754d7d8da)

   </details>

### Creation d'un Shared Folder
- Dans le disque C, créez un dossier partagé nomé `File shared`, faites un clic droit dessus et rendez-vous dans `Give access to`, selectionnez `Specific people...`, choissisez le groupe `HR` et selectionnez `Read/Write` dans les `Permissions Level`. votre dossier est partagé.


   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/b377221f-aacb-412c-9cca-0c77afb9a444)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/975fed5c-261e-4ed6-b828-a4b24e7a6738)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/cb621dad-010e-4510-ab05-6ff878129adc)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/cd785d5e-9f60-4608-a1dc-4a2992e74e68)

   </details>
- Connectez vous avec un utilisateur du groupe `HR`, consultez l'explorateur de fichier et rendez-vous dans `Network`. Un message apparaitra cliquez sur `Click to change` en haut de la page. Ensuite, un fois le serveur chargé, connectez vous avec vos identifant administrateur. Vous verrez ensuite le contenu du fichier.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/79f986bd-2f8a-4c85-b91d-62bbde945f6e)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/b8378da9-5a41-4630-83a5-07ea3b11ab4c)

   </details>
### Creation de deux fichiers CSV 
- Rendez vous sur le fichier partagé `File sharing` et créez deux fichiers `csv` que vous appelerez `creation` et `supression`
   <details><summary>Cliquez pour voir les images d'aide</summary>
   
  ![image](https://github.com/Ditch04/Admin3T/assets/93133032/ef369128-27a1-4151-b6be-534cfca2d864)
  ![image](https://github.com/Ditch04/Admin3T/assets/93133032/3051b00c-8cdd-4715-a694-2ed2a81fb0c4)

   </details>

### Creation d'une GPO
- Rendez-vous dans votre serveur windows sur l'onglet `Group Policy Objects` dans votre Active Directory. Créez en une nouvelle que vous nommerez `creation disque réseau`.
   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/35b76778-9b80-4ab1-83b5-5e5247faf980)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/461073ee-ac88-4651-abce-600deea6f9c4)

   </details>
- Faites un clic droit sur la nouvelle GPO, allez dans `Edit`puis dans `Drive Maps`, selectionnez `New` et `Mapped Drive`

   <details><summary>Cliquez pour voir les images d'aide</summary>

   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/43c7c9bd-fd35-47eb-8fd7-21db48658d4f)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/c889acd1-67bc-40dc-a80d-db8eee5122a2)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/50b06c12-57a8-4d4e-a7ac-e0c67557541b)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/358da8e5-d359-4a40-89ad-8fc2724d9340)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/d6a54ec0-3d57-4bcf-aacb-821809948d9a)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/7f654aae-de8f-43c3-9626-90acbb47da8b)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/d7604783-0ed9-4eb8-b557-1034d98b0b3c)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/2921adb9-d5e1-4bfa-89b2-d09f403758f4)
   ![image](https://github.com/Ditch04/Admin3T/assets/93133032/1fb5eef2-d1b0-4e10-8cd0-40ab9c02a92c)


   </details>
## Exécution automatique du script
Voir [TP03-Automatisation](https://github.com/Ditch04/Admin3T/wiki/LABO-3#automatisation)