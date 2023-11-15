1. Changement de l'adresse mac : 
    - Activez la connection en SSH sur l'ESXi.
    - Allez sur votre machine hôte, connecté vous en SSH et mettez cette commande : `esxcfg-advcfg -s 1 /Net/FollowHardwareMac`.
    - Redémarrez la VM ESXi dans le proxmox.

2.  Changement de Gateway : 
    - Appliquez l'addrese de la gateway se terminant par `.254` sur la VM de votre serveur.
      ![image](https://github.com/Ditch04/Admin3T/assets/93133032/adee1850-4360-46c2-8048-2c1c6f99a69d)
    - Changez aussi dans la zone DNS, pour ceci allez dans : `this serveur—> cliquer sur adresse by dhcp —> properties—> IPv4 —> change les valeurs`.
      ![image](https://github.com/Ditch04/Admin3T/assets/93133032/1d53ccf9-15e6-4150-aa37-fd831bbf4d20)
      ![image](https://github.com/Ditch04/Admin3T/assets/93133032/526c0b4c-49a4-4f1e-a150-258ed7b1b088)
      ![image](https://github.com/Ditch04/Admin3T/assets/93133032/d414d839-9b4d-44d5-9678-b54e7f40d808)
      ![image](https://github.com/Ditch04/Admin3T/assets/93133032/2626c832-bd75-4e72-87c7-0edcaa32f443)

3. Changé le serveur DNS dans le pool du DHCP : 
    - ICI. 
     ![image](https://github.com/Ditch04/Admin3T/assets/93133032/9c6928af-0494-45f8-8e55-400a901e340b)


4. Ping entre VM dans l'hyperviseur :
    - Vous devez ping le windows serveur d'un autre groupe dans le même Hyperviseur, ici nous pingons `172.31.214.1`.
    - Ne fonctionne pas pour l'instant.

4. VOILA VOUS AVEZ INTERNET SUR VOS VMs : 
     - sur le server Windows :
       ![image](https://github.com/Ditch04/Admin3T/assets/93133032/83cffe26-c838-4263-9ccc-c89e1672bcfb)
    - sur le client Zorin :
       ![image](https://github.com/Ditch04/Admin3T/assets/93133032/273fa76c-b780-439c-b169-a79c8ed0e2b5)


