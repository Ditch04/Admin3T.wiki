# Installation Windows Server 

### Loïc Dero & Dylan Feron

## Table des matières : 


## Accès à l'ESXi
Pour commencer, accédez à l'interface de gestion de votre ESXi 
<details><summary> Voir les images pour vous aider </summary>

![image1](https://github.com/Ditch04/Admin3T/assets/119525664/3dbac6dc-43c5-4f46-94ae-f3bea080252f) 
</details>


## Installation du serveur Windows Server
1. La première étape consiste à installer votre serveur Windows sur votre ESXi. 
Créez une machine virtuelle en lui attribuant 2 coeurs, 2Go de RAM et 50 Go de disque. 
   <details><summary> Voir les images pour vous aider </summary>

   ![image2](https://github.com/Ditch04/Admin3T/assets/119525664/bea69b3f-5bb0-4460-9d94-a5f77affe508)
   ![image3](https://github.com/Ditch04/Admin3T/assets/119525664/f1aa1aeb-3219-42c5-bcb0-d922fb4e4266)
   ![image4](https://github.com/Ditch04/Admin3T/assets/119525664/ca5c4232-78b4-4d12-9685-00963260408b)
   ![image5](https://github.com/Ditch04/Admin3T/assets/119525664/aba61eaf-6e05-4577-aa62-1fd435b8f7d4)
   ![image6](https://github.com/Ditch04/Admin3T/assets/119525664/de4d7ad9-89c5-45bc-a4a0-477242baa903)
   </details>


2. Commencez ensuite l'installation à l'aide de l'ISO disponible dans le `datastore ISO` (fichier `SERVER_EVAL_x64FRE_en-us.iso`).
   <details><summary> Voir les images pour vous aider </summary>

   ![image7](https://github.com/Ditch04/Admin3T/assets/119525664/c5de1811-2245-4df2-98cc-55f38db119a4)
   ![image9](https://github.com/Ditch04/Admin3T/assets/119525664/acd53b1f-b165-40a3-a8c4-862b7aea57dd)
   </details> 


3. Choisissez la version standard de Windows Server avec l'option `Desktop Expérience` pour bénéficier d'une interface graphique.

   <details><summary> Voir les images pour vous aider </summary>

   ![image8](https://github.com/Ditch04/Admin3T/assets/119525664/419fda5a-844e-4145-8d4a-3e1f1ad80817)
   </details>


4. Sélectionnez l'installation `Custom` puis le disque où vous souhaitez l'installer, votre username et mot de passe. 

   <details><summary> Voir les images pour vous aider </summary>

   ![image10](https://github.com/Ditch04/Admin3T/assets/119525664/d859e0a3-86c6-43dc-86fc-75fd289d737d)
   ![image11](https://github.com/Ditch04/Admin3T/assets/119525664/4a6dd738-0c22-468e-ac68-b90898fca88a)
   ![image12](https://github.com/Ditch04/Admin3T/assets/119525664/875e4165-3c78-4c75-aa7f-5e9da813a970)
   ![image13](https://github.com/Ditch04/Admin3T/assets/119525664/c980a27a-b4e1-4645-8b63-6488294ccfdf)
   </details>

5. Vous devriez ensuite arriver sur l'écran verrouillé de votre nouvelle machine Window Server. 

   <details><summary> Voir les images pour vous aider </summary>

   ![image14](https://github.com/Ditch04/Admin3T/assets/119525664/d84f2fcf-a884-42f4-8dfb-e28f4cc282f4)
   </summary>


## Configuration du Windows Server 

1. Déverrouillez votre nouveau Windows Server à l'aide des touches `Ctrl + Alt + Del`. 

   <details><summary> Voir les images pour vous aider </summary>
   
   ![image14](https://github.com/Ditch04/Admin3T/assets/119525664/661e649f-1dd0-45a6-b95e-eadcf561c73e)
   ![image15](https://github.com/Ditch04/Admin3T/assets/119525664/3faa6f69-4f4f-4d01-b18e-c1d6f7332637)
   </details>

2. Accédez ensuite au Server Manager pour configurer quelques points. 

   <details><summary> Voir les images pour vous aider </summary>
   
   ![image16](https://github.com/Ditch04/Admin3T/assets/119525664/8d51298d-bedd-4fbd-b07a-c4a7ff07545c)
   </details>

3. Changez le nom de votre serveur de manière à le reconnaitre. 
 
   <details><summary> Voir les images pour vous aider </summary>

   ![image17](https://github.com/Ditch04/Admin3T/assets/119525664/e914d984-5e07-4fdb-8770-2349c27920d0)
   ![image18](https://github.com/Ditch04/Admin3T/assets/119525664/cad5df16-92aa-4783-9e9e-566184f84196)
   </details>

4. Appliquez les changements. Vous devez ensuite redémarrer votre machine afin de rendre ces paramètres actifs. 

   <details><summary> Voir les images pour vous aider </summary>

   ![image20](https://github.com/Ditch04/Admin3T/assets/119525664/46f6fb33-7ade-457f-b735-bae7e62e4fcd)
   ![image19](https://github.com/Ditch04/Admin3T/assets/119525664/4a2aa392-9611-42c2-b6e9-c076fe7fdd98)
   </details>

5. Une fois votre machine redémarrée, accédez aux réglages du fuseau horaire et sélectionnez celui qui correspond au vôtre. 

   <details><summary> Voir les images pour vous aider </summary>

   ![image21](https://github.com/Ditch04/Admin3T/assets/119525664/fe6e66d3-2170-4b4d-a704-5f8095552509)
   ![image23](https://github.com/Ditch04/Admin3T/assets/119525664/42088e03-e210-4707-a069-1c33175bfe7f)
   ![image22](https://github.com/Ditch04/Admin3T/assets/119525664/63c30d43-e15f-46f6-96e6-99ee4d479a9d)
   </details>

6. Vous allez ensuite configurer l'adressage statique de votre serveur, dans le paramètre `Ethernet0`. Lors de votre clic, une nouvelle fenêtre s'ouvre, faites un clic droit sur `Ethernet0` et accédez aux `Properties`. Sélectionnez l'IPv4 et cliquez sur Properties. Sélectionnez `Use the following IP address` et configurez l'adressage statique. L'adresse du DNS est la même que celle de la machine.
   

   <details><summary> Voir les images pour vous aider </summary>
   
   ![image24](https://github.com/Ditch04/Admin3T/assets/119525664/124ba8ce-a907-4ef8-8d4b-523010e6e403)
   ![image25](https://github.com/Ditch04/Admin3T/assets/119525664/34dd67be-ea84-4489-92cd-c7ce954da530)
   ![image26](https://github.com/Ditch04/Admin3T/assets/119525664/7abd9725-1bb6-4134-b1ef-ccb3ef93b5e0)
   ![image27](https://github.com/Ditch04/Admin3T/assets/119525664/4b412edc-c3fe-462c-8d72-b2321aa39492)
   ![image28](https://github.com/Ditch04/Admin3T/assets/119525664/8d335c4d-7597-406d-9a2b-b3945218a733)
   </details>


7. Vous allez configurer les rôles que votre serveur va tenir ainsi que les features. 
   * Rendez-vous dans le dashboard et cliquez sur `add roles and features`. 
   * Sélectionnez `Role-based or feature-based installation`. 
   * Choisissez votre serveur depuis le server pool.
   * Cochez les rôles que votre serveur doit occuper : `DHCP Server`, `DNS Server`, `Active Directory Domain Services` et `File and storage services`.
   * Passez ensuite les étapes suivantes et pour finir, installez. 

   <details><summary> Voir les images pour vous aider </summary>

   ![image31](https://github.com/Ditch04/Admin3T/assets/119525664/be58e31d-29c4-4946-9979-8a9eefa57a8d)
   ![image32](https://github.com/Ditch04/Admin3T/assets/119525664/c4bd35b9-e080-460e-a45f-401e29edd6b9)
   ![image33](https://github.com/Ditch04/Admin3T/assets/119525664/7a46cdc9-1247-4b73-b9e0-eea5e3403dd5)
   ![image34](https://github.com/Ditch04/Admin3T/assets/119525664/80f62521-8cfe-434a-831b-6741fc89b010)
   ![image35](https://github.com/Ditch04/Admin3T/assets/119525664/e8e2d76e-36af-41eb-8684-f450930aa273)
   </details>
   
   <details><summary>Si tout s'est passé comme prévu, vous devriez voir ceci.</summary> 

   ![image36](https://github.com/Ditch04/Admin3T/assets/119525664/2bb86a99-42f4-45e8-8f5a-510f43bda701)
   </details>


8. Promouvez votre serveur en tant que Domain Controller.
   * Cliquez sur le drapeau en haut à droite 
![Drapeau](https://github.com/Ditch04/Admin3T/assets/119525664/0d03d169-368b-4048-92fd-28b692c4ce8e)
, puis sur `Promote this server to a domain controller`.
   * Sélectionnez ensuite `Add a new forest` et renseignez votre nom de domaine dans le champs prévu pour et passez à l'étape suivante.
   * Renseignez un mot de passe et confirmez le. 
   * Passez les étapes suivantes jusqu'à ce qu'on vous demande le nom de domaine du NetBIOS, renseignez-le. 
   * Passez les étapes suivantes et procédez à l'installation. 
   * Votre machine va redémarrer. 

   <details><summary> Voir les images pour vous aider </summary>
   
   ![image37](https://github.com/Ditch04/Admin3T/assets/119525664/999df017-7c80-4707-87cd-0778f71cc242)
   ![image38](https://github.com/Ditch04/Admin3T/assets/119525664/fc60c59c-fe29-4fdc-95cf-1d3043a6d479)
   ![image39](https://github.com/Ditch04/Admin3T/assets/119525664/88e2b406-0cf4-4d30-af45-32162439e693)
   ![image40](https://github.com/Ditch04/Admin3T/assets/119525664/5f1ae386-d87d-40bc-bece-404316d162f7)
   ![image41](https://github.com/Ditch04/Admin3T/assets/119525664/1ca71c18-65ee-4332-9325-2ceaba9f16b3)
   ![image42](https://github.com/Ditch04/Admin3T/assets/119525664/9ffec6a1-c887-4d9b-9fb6-490a7198e96f)
   ![image43](https://github.com/Ditch04/Admin3T/assets/119525664/759a47f0-c351-491a-9de4-a65a817e5fd3)
   </details>

9. Vérifiez l'installation en tapant les commandes suivantes dans votre invité de commandes : `dcdiag` et `dcdiag /test:DNS`. 
   Si tout se passe comme prévu, les test devraient passer et vous devriez voir ce qui suit. 
   
   <details><summary>dcdiag</summary>
   
   ![image44](https://github.com/Ditch04/Admin3T/assets/119525664/eb9ad8da-8183-4c26-96ae-77948e2d6acf)
   </details>

   <details><summary>dcdiag /test:DNS</summary>
   
   ![image45](https://github.com/Ditch04/Admin3T/assets/119525664/f3dcb8dc-844c-476d-b00a-99cb42844436)
   </details>


## Réponses aux questions 

__1. Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?__

_La OU est une unité de gestion dans une Active Directory (AD), elle permet la hiérarchisation et l'organisation des objets AD. Elle sert aussi à créer des structures opérationnelles logique ainsi qu'à appliquer des stratégies de sécurité de groupe à des ensembles spécifiques objets._

__2. Qu’est-ce qu’une GPO? A quoi ça sert?__

_Les Group Policy Object sont des object d'Active Directory qui permetent de définir des paramètres de configuration, de sécurité de gestion pour les utilisateurs et les ordinateurs au seins d'un domaine. Les GPO facilitent la gestion centralisée des paramètres d'un réseau._


__3. Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope?__

_Les Sécurity Groups sont pricipalement utilisés pour gérer les autorisations et l'accès aux ressources, tandis que les Distribution Groups sont utilisés pour simplifier l'envoi d'e-mail à un groupe à un groupe de personnes. Les scopes globaux et universels déterminent l'étendue de la portée des groupes dans des environnements Active Directory complexes._

___Resources___

* Site de [Techtarget](https://www.techtarget.com/searchwindowsserver/definition/organizational-unit-OU) sur les Organisational Unit, consulté le 5-11-23.
* Article d'[IBM](https://www.ibm.com/docs/en/ftmswsfz300?topic=concepts-organizational-unit) sur les Organisational Unit, consulté le 5-11-23.
* Information de [Microsoft](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-objects) sur les GPO, consulté le 5-11-23.
* Article de [Varonis](https://www.varonis.com/blog/group-policy-objects) sur les GPO, consulté le 5-11-23.
* Article de [Netwrix](https://blog.netwrix.com/group-policy/) sur les GPO, consulté le 5-11-23.
* [Vidéo YOUTUBE](https://www.youtube.com/watch?v=nhW-0qZzjy4&pp=ygUfbGVzIGJhc2VzIGRlIGwnYWN0aXZlIGRpcmVjdG9yeQ%3D%3D) sur les bases des Active Directory, consulté le 5-11-23.
* Information de [Microsoft](https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/compare-groups?view=o365-worldwide) sur la comparaison entre diférent groupes de l'AD, consulté le 5-11-23.
* Article de comparaison des deux groupes de [Netwrix](https://blog.netwrix.com/2023/04/28/active-directory-security-groups-vs-distribution-groups/), consulté le 5-11-23.
* Documentation d'[AWS](https://docs.aws.amazon.com/fr_fr/vpc/latest/userguide/security-groups.html) sur les groupes d'une AD, consulté le 5-11-23.