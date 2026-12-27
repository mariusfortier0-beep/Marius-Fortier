ASCEND — première version installable

CONTENU
- index.html : application
- manifest.json : configuration installable
- sw.js : cache hors ligne de base
- icon-192.png et icon-512.png : icônes

MISE EN LIGNE
L'application doit être publiée sur une adresse HTTPS pour être installée comme PWA sur iPhone.
Option simple : créer un dépôt GitHub, ajouter les fichiers à la racine, puis activer GitHub Pages dans Settings > Pages > Deploy from a branch > main / root.
Attendre la publication, ouvrir l'adresse HTTPS dans Safari sur l'iPhone, appuyer sur Partager > Sur l'écran d'accueil > Ajouter.

SAUVEGARDE
Les données sont enregistrées automatiquement dans le stockage local du navigateur (localStorage) de cet appareil. Elles ne sont pas synchronisées entre appareils et peuvent être perdues si les données du site sont effacées. Une sauvegarde cloud avec compte utilisateur nécessitera ensuite un service backend et une configuration supplémentaire.

NOTE
Il s'agit d'une première version personnelle, sans compte ni synchronisation cloud. Le planning est éditable, les habitudes sont datées et l'historique quotidien est conservé sur cet appareil.
