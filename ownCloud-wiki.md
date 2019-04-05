# Wiki ownCloud
**Ce wiki a pour but de mettre en lumière les éventuels problèmes rencontrés lors de la mise en place d'ownCloud sur un serveur.**

## Explication d'ownCloud

ownCloud est un logiciel libre offrant une plateforme de services de stockage et partage de fichiers et d'applications diverses en ligne. Il est présenté comme une alternative à Dropbox, lequel est basé sur un cloud public.

## Mise en place d'ownCloud

Afin de mettre en place ownCloud, nous avons utilisé un serveur "lamp" fourni par bitnami avec ownCloud intégré. Voici le lien : https://bitnami.com/stack/owncloud.  
Une fois le serveur "lamp" installé, il suffit de lancer la machine virtuelle sur laquelle le serveur a été installé et l'accès à ownCloud est disponible. Aucune configuration machine spécifique n'est nécessaire. 

## Problème(s) rencontré(s) 

En premier lieu, il est important de noter que l'archivage automatique des documents n'est pas possible sans créer de script prévu à cette effet. 
De plus, notre client(e) nous a demandé s'il était possible de changer la page d’accueil d'ownCloud. Après recherche, il s'est avéré que cela n'était pas possible.