# INDEX – Devis & facturation : mise en place sur plusieurs PC

Ce dossier contient la version autonome de l'outil. Elle n'a pas besoin de compte Claude :
chaque PC ouvre une adresse web, saisit le compte de l'entreprise, puis son PIN personnel.

## 1. Créer la base de données (une seule fois, environ 10 minutes)

1. Allez sur https://console.firebase.google.com et créez un projet (offre gratuite).
2. Dans le projet : « Ajouter une application » → Web (icône `</>`). Gardez le bloc `firebaseConfig` affiché.
3. **Authentication** → Commencer → Méthode de connexion → activez **E-mail/Mot de passe**.
   Onglet « Utilisateurs » → Ajouter un utilisateur : e-mail + mot de passe de l'entreprise.
   Ne pas activer la connexion anonyme.
4. **Firestore Database** → Créer une base de données (mode production, région au choix).
   Onglet « Règles » : collez le contenu du fichier `firestore.rules`, puis Publier.

## 2. Mettre l'outil en ligne (deux façons)

**A. Le plus simple : Netlify Drop**
Sur https://app.netlify.com/drop, glissez le dossier `public`. Vous obtenez une adresse web
à ouvrir sur chaque PC. (Un compte gratuit permet de garder l'adresse.)

**B. Firebase Hosting** (même projet)
Installez Node.js, puis dans ce dossier :

    npm install -g firebase-tools
    firebase login
    firebase use --add        (choisir votre projet)
    firebase deploy

## 3. Premier lancement

1. Ouvrez l'adresse. Collez le bloc `firebaseConfig` quand il est demandé (une fois par PC).
   Pour éviter cette étape sur chaque PC : ouvrez `public/index.html` dans un éditeur de texte,
   cherchez `const FIREBASE_CONFIG=null;` et remplacez `null` par le bloc `{ apiKey: "...", ... }`,
   puis remettez le dossier en ligne.
2. Connectez-vous avec l'e-mail et le mot de passe de l'entreprise (une fois par PC).
3. Créez le compte **Responsable** (nom + PIN de 4 à 8 chiffres).
4. Page « Comptes » : créez les comptes **Gérant** et **Caisse**.

## 4. Reprendre les données de la version Claude

Dans l'ancienne version : « ⬇ Sauvegarde (JSON) ». Dans la nouvelle : « ⬆ Importer ».
Les devis, clients, prix, vitrages et coordonnées sont repris. Les comptes PIN sont à recréer.

## 5. Bon à savoir

- Seules les personnes qui connaissent l'e-mail et le mot de passe de l'entreprise peuvent accéder
  aux données. Changez ce mot de passe dans Firebase (Authentication) si un employé part.
- Les PIN Responsable / Gérant / Caisse répartissent les droits entre le personnel.
- Faites une sauvegarde régulière : « ⬇ Export Excel » et « ⬇ Sauvegarde (JSON) ».
- L'offre gratuite de Firebase suffit pour 3 postes. Une coupure Internet est tolérée :
  les modifications se synchronisent à la reconnexion.
