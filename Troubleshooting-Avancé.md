Léon de Ryckel, 2TL2, 01/01/2024

Problème: Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, l'administrateur système a été renvoyé suite à une faute grave.  Il semblerait qu'il soit parti en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  

## Collecte des symptômes/Outils utilisé

- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa), démarrer apache2 sur le serveur www et allumer toutes les machines

- **ping:**  La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que le directeur se plaint de ne plus avoir accès au site on va déjà essayer de voir si on peut se connecter avec un ping depuis la machine directeur vers l'url www.woodytoys.lab 
<img width="669" alt="Capture d’écran 2024-01-01 à 15 54 51" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/a9eea78c-2a23-45a2-86b2-243f0d0c31a6">
<br> On voit que le ping ne fonctionne pas et que le serveur n'est pas joignable. Mais si on regarde attentivement on a déjà un premier indicateur de ce qui ne vas pas, la machine directeur essaye de faire un ping sur l'adresse 192.168.0.7 qui n'est pas l'adresse du serveur www (192.168.0.4). On peut donc affirmer que lr problème se trouve au niveau du dns qui ne donne pas la bonne adresse ip pour le nom le domain woodytoys.ab
