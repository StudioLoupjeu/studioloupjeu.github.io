# Mettre le site en ligne (GitHub Pages, gratuit)

Tout se fait dans le navigateur. Aucun logiciel à installer.

## 0. Avant de commencer
Ouvrez `index.html`, `confidentialite.html` et `privacy.html` avec le Bloc-notes.
Remplacez partout `CONTACT_EMAIL` par votre vraie adresse e-mail. Enregistrez.
Mettez vos images dans le dossier `images` (icone.png, capture1.png ... capture6.png).

## 1. Créer un compte
Allez sur https://github.com et cliquez sur **Sign up**. Choisissez un nom d'utilisateur (exemple : `studioloup`). Ce nom apparaîtra dans l'adresse du site.

## 2. Créer le dépôt
Cliquez sur **+** (en haut à droite) puis **New repository**.
- Choix A (le plus simple) : nommez-le exactement `<nom>.github.io` (exemple : `studioloup.github.io`).
- Choix B : nommez-le `studio-loup`.
Cochez **Public**, puis cliquez sur **Create repository**.

## 3. Envoyer les fichiers
Dans le dépôt, cliquez sur **Add file > Upload files** (ou sur le lien « uploading an existing file »).
Glissez-déposez tout le contenu du dossier `site_studio_loup` (les fichiers ET le dossier `images`).
Le fichier `.nojekyll` est caché sous Windows : s'il ne passe pas, ce n'est pas grave.
En bas, cliquez sur **Commit changes**.

## 4. Activer GitHub Pages
Allez dans **Settings** puis **Pages** (menu de gauche).
Dans « Source », choisissez **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.

## 5. Attendre
Attendez 1 à 5 minutes, puis rechargez la page **Settings > Pages** : l'adresse du site s'affiche en haut.

## 6. Vos adresses
Choix A (`<nom>.github.io`) :
- Accueil : `https://<nom>.github.io/`
- Politique : `https://<nom>.github.io/confidentialite.html` (anglais : `https://<nom>.github.io/privacy.html`)

Choix B (`studio-loup`) :
- Accueil : `https://<nom>.github.io/studio-loup/`
- Politique : `https://<nom>.github.io/studio-loup/confidentialite.html` (anglais : `.../privacy.html`)

Ouvrez ces adresses pour vérifier qu'elles marchent.

## 7. Google Play Console
Dans la Play Console, ouvrez votre jeu, puis **Contenu de l'appli > Règles de confidentialité**.
Collez l'adresse de la politique (par exemple `https://<nom>.github.io/confidentialite.html`) et enregistrez.
Vous pouvez aussi mettre l'adresse de l'accueil comme « Site Web » dans la fiche du Play Store.

## Modifier plus tard
Refaites **Add file > Upload files** avec le fichier modifié : il remplace l'ancien. Le site se met à jour en quelques minutes.
