# Carbon

Éditeur de documents en ligne façon Word ou Google Docs, en deux pages : l'accueil (`index.html`) pour choisir ou créer un document, et l'éditeur (`editeur.html`).

## Fonctionnalités

- Page d'accueil : liste des documents enregistrés (aperçu, date), création et suppression
- Plusieurs documents, sauvegardés automatiquement dans le navigateur (localStorage)
- Feuille A4 paginée ligne par ligne
- Titre du document dans la barre du haut
- Menus : FILE, EDIT, VIEW, INSERT, FORMAT, TOOLS, TABLE
- Barre d'outils centrée au-dessus de la feuille (gras, couleurs, polices, tableaux…)
- Zoom et sauvegarde automatique
- Thème clair / sombre (suit les préférences du système)
- 400 polices Google Fonts (chargées à la demande) + polices système
- Chat IA Groq intégré sur le côté, capable de mettre en forme et de modifier le document via des outils

## Utilisation

Ouvrez `index.html` (accueil) : créez un document ou ouvrez-en un existant, ce qui lance `editeur.html`. Pour le chat IA, collez votre clé API Groq (`gsk_…`) dans le panneau de chat : elle n'est jamais stockée sur un serveur, elle reste dans votre navigateur.

## Déploiement

Application 100 % front-end, sans build. Elle peut être servie par n'importe quel hébergeur statique (GitHub Pages, Netlify, etc.).
