# coloresandinos.ca — site statique trilingue

    /index.html       anglais (par défaut)
    /fr/index.html    français
    /es/index.html    espagnol
    /favicon.svg

## À copier depuis l'ancien serveur, à la racine
- `images/colores2004.jpg`, `images/covertaki.jpg`, `images/coveryacumama.jpg`
- le dossier `mp3/` (guitarrita, condor, pueblito, deotavalo, aires, shamuy)

## À fournir par le groupe
- `images/galerie/photo-1.jpg` à `photo-4.jpg` (carrées, environ 1200 px)
- Une photo du groupe en haute résolution, pour remplacer colores2004.jpg (461 px)
- Les instruments de chaque musicien et les dates de concert (cherche les [CROCHETS])

## Déploiement Cloudflare Pages
1. Pousser ce dossier dans un dépôt GitHub.
2. Cloudflare › Workers & Pages › Create › Pages › Connect to Git.
3. Framework : None. Build command : vide. Output directory : `/`.
4. Custom domain : coloresandinos.ca. Le HTTPS est automatique.
