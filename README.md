# Site M Group — déploiement Vercel

Site statique (aucune compilation). Fichiers : `index.html`, `vercel.json`, `favicon.svg`, `robots.txt`, dossier `assets/`.

## Déployer (méthode 1 : ligne de commande)
1. Installer Node.js puis : `npm i -g vercel`
2. Dans ce dossier : `vercel` (première fois : connexion, répondre Entrée aux questions)
3. Mise en ligne finale : `vercel --prod`

## Déployer (méthode 2 : GitHub)
1. Créer un dépôt GitHub et y envoyer ce dossier.
2. Sur vercel.com : Add New → Project → Import le dépôt → Framework Preset « Other » → Deploy.

## Domaine
Vercel → Project → Settings → Domains → ajouter votre nom de domaine.

## Changer les photos / ajouter une vidéo
Dans `index.html`, cherchez `var MEDIA=`.
- `hero` : photo de l'accueil. `svc` : une photo par service (Lessive, Repassage, Ménage, Airbnb, Pro). Chaîne vide = illustration animée.
- Vos propres photos : mettez-les dans `assets/` et écrivez `/assets/ma-photo.jpg`.
- Vidéo d'accueil : mettez un `.mp4` léger dans `assets/` et écrivez `video:'/assets/hero.mp4'`.

## Crédits photos (licence Unsplash, usage libre)
Annie Spratt (linge, repassage), sidath vimukthi (chambre).
