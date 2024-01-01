Léon de Ryckel, 2TL2, 01/01/2024

Problème: Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, l'administrateur système a été renvoyé suite à une faute grave.  Il semblerait qu'il soit parti en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  

## Collecte des symptômes/Outils utilisé 1

- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa), démarrer apache2 sur le serveur www et allumer toutes les machines

- **ping:**  La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que le directeur se plaint de ne plus avoir accès au site on va déjà essayer de voir si on peut se connecter avec un ping depuis la machine directeur vers l'url www.woodytoys.lab 
<br><img width="669" alt="Capture d’écran 2024-01-01 à 15 54 51" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/a9eea78c-2a23-45a2-86b2-243f0d0c31a6">
<br> On voit que le ping ne fonctionne pas et que le serveur n'est pas joignable. Mais si on regarde attentivement on a déjà un premier indicateur de ce qui ne vas pas, la machine directeur essaye de faire un ping sur l'adresse 192.168.0.7 qui n'est pas l'adresse du serveur www (192.168.0.4). On peut donc affirmer que lr problème se trouve au niveau du dns qui ne donne pas la bonne adresse ip pour le nom le domain woodytoys.lab

- **dig:** Cette commande permet d'interroger les serveurs de noms de domaine (DNS) pour divers types d'informations liées au DNS. On va en quelque sorte forcer la requête à passer par le soa en précisant son adresse ip. On va l'utiliser depuis la machine directeur avec un dig @192.168.0.2 www.woodytoys.lab on va mettre l'adresse du soa car c'est que se trouve le fichier de zone woodytoys.lab et on va voir ce que l'on recoit
<br> <img width="639" alt="Capture d’écran 2024-01-01 à 16 20 48" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/fb367e1c-83cb-40fa-ae86-49e24fa401f5">
<br> Pour confirmer ce qu'on a obtenu dans le ping, le dig nous renvoie bien que le soa nous dit que le www.woodytoys.lab se trouve à l'adresse 192.168.0.7 ce qui n'est donc pas juste il y a donc un problème dans la configuration du fichier de zone woodytoys.lab

- **Wireshark:** Nous allons voir ce qu'il se passe dans les paquets au niveau du soa quand on fait un dig @192.168.0.2 www.woodytoys.lab
<img width="1219" alt="Capture d’écran 2024-01-01 à 16 24 20" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/ac7e5a24-bf40-402a-a5f5-a837b2e09d8c">
<img width="559" alt="Capture d’écran 2024-01-01 à 16 24 51" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/1e57e64e-d9fe-4625-9a31-bb7414913e13">
<br> On peut voir dans cette trace que le soa répond bien à la machine directeur et lui dis que pour lui l'ip pour l'url www.woodytoys.lab est 192.168.0.7 car c'est comme ca que c'est configuré dans son fichier de zone.

## Description du problème 1

Suites aux symptômes collecté ci-dessus, on peut affirmer que le problème vient du fait que le dns n'arrive pas à donner la bonne adresse ip pour l'url www.woodytoys.lab. Plus particulièrement le soa car comme l'on peut le voir dans la trace wireshark, le fichier de zone n'est surement pas bien configuré et renvoie vers l'adresse 192.168.0.7 alors qu'il devrait nous renvoyer vers l'adresse 192.168.0.4

## Résolution du problème 1
- Comme ce qu'on imaginait, le fichier de zone woodytoys est mal configuré pour le www on va donc changer cela pour que le nom de domaine www.woodytoys.lab renvoie vers l'adresse 192.168.0.4 (le serveur web) et non 192.168.0.7 . On va ensuite redémarrer le soa et le relancer pour que tout se mette à jour
<br><img width="677" alt="Capture d’écran 2024-01-01 à 16 39 44" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/146c8ad2-0f28-4e3d-8674-e1b7e7a1b186">
<br><img width="395" alt="Capture d’écran 2024-01-01 à 16 40 02" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/d496df2b-c2bd-423f-a13d-cd91532ba239">
- On va refaire un ping sur www.woodytoys.lab depuis la machine directeur et l'on voit bien que ca marche maintenant, le ping fonctionne et va bien vers l'adresse du www donc 192.168.0.4
<br><img width="715" alt="Capture d’écran 2024-01-01 à 16 44 51" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/c7078318-e4c9-4926-957e-da5be38327b0">
- Pareil avec le dig sur le soa qui nous dit bien que maintenant www.woodytoys.lab est à l'adresse ip 192.168.0.4
<br><img width="573" alt="Capture d’écran 2024-01-01 à 16 46 18" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/948c5845-d371-480b-9a4d-9f28cff0ffd8">
- Petite confirmation avec wireshark au niveau du soa qui renvoie bien 192.168.0.4 cette fois-ci.
<br><img width="605" alt="Capture d’écran 2024-01-01 à 16 43 17" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/71bb9881-3b52-4d4c-b27b-3e34ed6066ab">

## Collecte des symptômes/Outils utilisé 2

- **links:** Maintenant que la machine directeur sait faire un ping sur l'adresse www.woodytoys.lab on va maintenant essayer de faire un links pour ouvrir la page car c'est ce qui doit fonctionner au final. links permet d'ouvrir un site en lui donnant son url. On va donc faire un links depuis le poste directeur links http://www.woodytoys.lab pour voir si une page web veut bien s'ouvrir.
<br><img width="481" alt="Capture d’écran 2024-01-01 à 17 12 14" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/37dcab48-d345-40eb-bc2b-6a1e2f6a3f80">
<br> On peut voir que la connexion est refusé il y a donc un problème et on va investiguer dessus avec les commandes suivantes.

- **netstat:** On va donc faire un netstat -a sur la machine www pour voir ce qu'il s'y passe. La commande netstat -a est utilisée pour afficher tous les sockets en écoute ainsi que toutes les connexions établies sur le serveur. Cette commande va nous permettre aussi de voir sur quel port apache écoute.
<br> <img width="694" alt="Capture d’écran 2024-01-01 à 17 29 39" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/339ff487-d611-43b4-8203-f76cb912d550">
<br> Voici le résultat de la commande et elle nous donne un bon indicateur du problème: le serveur est en train d'écouter sur l'adresse localhost et sur le port http (80). Le port est donc correct mais le serveur écoute seulement sur l'adresse localhost (127.0.0.1)

- **Wireshark:** On vas vérifier ce que nous dit wireshark sur le www quand on essaye de faire un links depuis la machine directeur sur http://www.woodytoys.lab
<br> <img width="688" alt="Capture d’écran 2024-01-01 à 18 33 56" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/a4b3e7d8-b825-443f-b4b2-5294638c31f5">
<br> Ici, on voit les requêtes tcp où le poste client essaye d'ouvrir la connexion et on voit directement les flags RST/ACK. Ces flags sont utilisés pour fermer une connexion de manière abrupte et envoyé depuis la machine www (192.168.0.4). la machine directeur veut faire une requete http donc par défaut sur le port 80 mais on voit que le serveur renvoie directement ce flag RST/ACK pour fermer directement la connexion car le serveur n'écoute pas sur les adresse autres que localhost (127.0.0.1).

## Description du problème 2

Le problème ici est que la connexion est refusé quand on veut ouvrir la page avec un links http://www.woodytoys.lab le problème vient du fait que le serveur est mal configuré car meme si il écoute bien sur le bon port (80), port par défaut pour les requêtes http, il n'écoute que sur l'adresse localhost qui est équivalent àl'adresse 127.0.0.1 . Le poste directeur se trouvant dans mon cas à l'adresse 192.168.0.34 (assigné par le dhcp) ne peut donc pas ouvrir la page web car le serveur n'est pas en écoute desssus.

## Résolution du problème 2

- Pour résoudre le probème, on va donc aller dans le fichier apache2.conf et on voit que le serveur écoute sur localhost:80
<br><img width="501" alt="Capture d’écran 2024-01-01 à 18 46 23" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/f8193819-f119-4508-8165-3606f59cdf30">

- On va donc modifier cela et juste écrire Listen 80 pour que le serveur écoute toutes les adresses sur le port 80
<br><img width="461" alt="Capture d’écran 2024-01-01 à 18 50 58" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/2ca4058a-8285-4e78-8a03-2cae62b4c3a5">

- Ensuite, pour voir si cela a bien marché on va redémarrer apache avec apache2clt restart et on va faire un links depuis la machine directeur pour voir si cela marche maintenant.
<br><img width="719" alt="Capture d’écran 2024-01-01 à 18 54 32" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/1943d33d-bdcc-4cd9-9c60-8e3a5ff6e0f4">
<br>On peut voir que maintenant c'est ok et que la page s'ouvre bien quand on fait un links http://www.woodytoys.lab depuis la machine directeur.

## Collecte des symptômes/Outils utilisé 3

- **links:** Maintenant que la machine directeur sait faire un links http://www.woodytoys.lab on va essayer de faire ce qu'il nous était demandé c'est à dire de savoir faire un links http://www et qu'on puisse y accéder via cet adresse
<br><img width="339" alt="Capture d’écran 2024-01-01 à 19 18 01" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/7847b7cb-f1c5-4799-a088-7506d051f97b">
<br>Cette fois-ci, la commande nous retourne qu'il n'y a pas d'hote trouvé pour cette adresse.

- **ping:** On va donc essayer de faire un ping sur www et celui ci nous renvoie qu'il ne connait pas de nom ou service pour www.

- **Wireshark:** Pour avoir plus d'informations sur ce qui ne va pas dans la requete ci-dessus on va regarder ce qu'il se passe sur wireshark au niveau du serveur www. Et on voit que rien ne se passe, la requete du links http://www n'arrive donc pas jusqu'à lui. On va donc faire la meme chose mais regarder ce qu'il se passe au niveau du dns pour voir si on a plus d'informations.
<img width="1335" alt="Capture d’écran 2024-01-01 à 19 25 09" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/4faf4deb-021f-4e9c-99a4-6abd58cd571b">
<br><img width="396" alt="Capture d’écran 2024-01-01 à 19 25 47" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/a79694c3-b555-4659-8f38-c162e4060180">
<br> On peut voir ici que le problème vient du fait que le dns répond qu'il n'y a aucun nom associé à www.woodytoys.tab . Notre requete, donc links http://www ou ping www devient donc www.woodytoys.tab et le dns n'y trouve aucun nom associé dans le soa.

## Description du problème 3

Le problème ici est que quand le client fait une requete vers www cela se tranforme automatiquement en www.woodytoys.tab ce qui n'est pas bon car nous voulons joindre le nom de domaine www.woodytoys.lab . Le poste directeur rajoute donc automatiquement woodytoys.tab à www ce qui ne marche donc pas.

## Résolution du problème 3

Pour résoudre ce problème et sachant que c'est le dhcp qui fournit toutes les informations sur le réseau au poste directeur, on va donc aller dans son fichier dhcpd.conf et aller modifier l'information qui est mauvaise. On voit bien que dans les option domain-name, le dhcp donne comme info woodytoys.tab alors que ca devrait etre woodytoys.lab on va donc changer cela.
<br><img width="545" alt="Capture d’écran 2024-01-01 à 19 35 19" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/ef2497fc-f230-4db5-adae-18cb63562c24">
<br><img width="406" alt="Capture d’écran 2024-01-01 à 19 37 26" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/9441b30c-3e64-4a4b-af09-6c17e7219f1a">

- Ensuite quand l'on veut relancer le dhcpd il dit qu'il y a déjà un processus en cours il va donc falloir le kill en retrouvant le numéro du dhcpd avec la commande ps -A
<br><img width="326" alt="Capture d’écran 2024-01-01 à 19 39 26" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/b09be03a-29b3-44b2-b552-2d8f901c41ec">

- Du coté de la machine directeur on va faire un dhclient -r qui va release la bail du dhcp actuel et on va en demander un nouveau avec dhclient pour avoir les informations à jour.
<br><img width="289" alt="Capture d’écran 2024-01-01 à 19 40 17" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/bb00bce9-c64a-4d87-a28d-7fd1adbc0777">

- Ensuite quand on refait un links http://www on arrive bien sur la meme page que quand on fait avec www.woodytoys.lab c'est donc bon!
<br><img width="710" alt="Capture d’écran 2024-01-01 à 19 40 46" src="https://github.com/leonderyckel/Troubleshooting-avanc-/assets/147375760/92ec4af1-ef88-4567-b44a-6dc3010e1e3f">




