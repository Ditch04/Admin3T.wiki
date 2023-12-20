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

### Creation de deux fichiers CSV 
- Rendez vous sur le fichier partagé `File sharing` et créez deux fichiers `csv` que vous appelerez `creation` et `supression`
   <details><summary>Cliquez pour voir les images d'aide</summary>
   
  ![image](https://github.com/Ditch04/Admin3T/assets/93133032/ef369128-27a1-4151-b6be-534cfca2d864)
  ![image](https://github.com/Ditch04/Admin3T/assets/93133032/3051b00c-8cdd-4715-a694-2ed2a81fb0c4)

   </details>

### Creation d'une GPO qui créer

## Exécution automatique du script
Voir 