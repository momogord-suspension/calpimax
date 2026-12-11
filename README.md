# Calpi Max - installation GitHub Pages

1. Créer un dépôt GitHub public, par exemple `calpi-max`.
2. Décompresser cette archive et envoyer les fichiers **à la racine** du dépôt (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`). Ne pas envoyer uniquement le ZIP.
3. Dans GitHub : Settings > Pages > Build and deployment > Source : Deploy from a branch > Branch : main > Folder : /(root) > Save.
4. Ouvrir l'adresse indiquée par GitHub Pages après publication.
5. iPhone : ouvrir dans Safari > Partager > Sur l'écran d'accueil > Ajouter. Android : ouvrir dans Chrome > menu > Installer l'application ou Ajouter à l'écran d'accueil.

L'application peut fonctionner hors ligne après un premier chargement réussi. Les modifications ne sont pas automatiquement sauvegardées dans un projet. Pour publier une mise à jour, remplacer les fichiers du dépôt et augmenter la version de CACHE dans sw.js.

Attention : GitHub Pages est public.
