# Carbon

Éditeur de documents en ligne façon Word ou Google Docs, en deux pages : l'accueil (`index.html`) pour choisir ou créer un document, et l'éditeur (`editeur.html`).

## Fonctionnalités

- Page d'accueil : liste des documents (aperçu, date), filtre de recherche, duplication, corbeille (30 jours)
- Plusieurs documents, sauvegarde automatique (IndexedDB, repli localStorage) + quota affiché
- Historique de versions (instantané toutes les 5 min, restauration en un clic)
- Alerte si le document est ouvert dans un autre onglet
- Imports : Word (.docx), Markdown, texte, HTML, document Carbon (.carbon.json)
- Exports : PDF (impression), Word (.doc), Markdown (.md), PNG de la feuille, .carbon.json, lien de partage
- En-tête, pied de page et numéros de page sur chaque page
- Commentaires annotés sur le texte, notes de bas de page, table des matières navigable
- Rechercher / remplacer avancé (casse, mot entier, tout remplacer, Ctrl+H)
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
