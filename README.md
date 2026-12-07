# Gestdev-01 – Devis & facturation (menuiserie aluminium / vitrage)

Outil de devis, factures, clients, catalogue et paiements, utilisable sur plusieurs PC en même temps.
Fichier principal : `index.html` (aucune installation, tout est dans ce fichier).
Les données sont enregistrées dans une base **Firebase (Firestore)** à vous ; l'accès est protégé par un
compte e-mail/mot de passe de l'entreprise, puis par un PIN personnel (Responsable, Gérant, Caisse).

## ⚠️ À lire avant de publier ce dépôt

`index.html` contient la liste de prix de l'entreprise (vitrages, aluminium, accessoires) et le logo par défaut.
**Si le dépôt est public, ces prix sont lisibles par tout le monde.** Deux options :
- rendre le dépôt **privé** (Settings → General → Danger Zone → Change visibility) et publier avec Netlify ou Firebase Hosting ;
- ou garder le dépôt public en sachant que les prix catalogue y figurent (les devis et clients, eux, restent dans Firebase).

## 1. Créer la base de données Firebase (une fois)

1. https://console.firebase.google.com → créer un projet (offre gratuite) → ajouter une application Web (`</>`) et garder le bloc `firebaseConfig`.
2. **Authentication** → Méthode de connexion → activer **E-mail/Mot de passe** → onglet Utilisateurs → ajouter l'utilisateur de l'entreprise. Ne pas activer l'accès anonyme.
3. **Firestore Database** → créer la base → onglet **Règles** → coller le contenu de `firestore.rules` → Publier.

## 2. Mettre l'outil en ligne (au choix)

- **GitHub Pages** (dépôt public) : Settings → Pages → Source « Deploy from a branch » → `main` / `(root)`.
  L'adresse sera `https://btphiveproject-crypto.github.io/Gestdev-01/`.
- **Netlify** : https://app.netlify.com → « Add new site » → « Import from Git » (fonctionne avec un dépôt privé).
- **Firebase Hosting** : `npm i -g firebase-tools`, `firebase login`, `firebase use --add`, `firebase deploy`.

## 3. Premier lancement

1. Ouvrir l'adresse sur chaque PC. Coller le bloc `firebaseConfig` quand il est demandé.
   Pour éviter cette étape sur chaque PC : dans `index.html`, remplacer `const FIREBASE_CONFIG=null;` par
   `const FIREBASE_CONFIG={ apiKey:"...", authDomain:"...", projectId:"...", appId:"..." };` puis republier.
   (La configuration Firebase n'est pas un secret : la sécurité vient des règles et du compte entreprise.)
2. Se connecter avec le compte e-mail de l'entreprise (une fois par PC).
3. Créer le compte **Responsable** (nom + PIN de 4 à 8 chiffres), puis les comptes **Gérant** et **Caisse** dans la page « Comptes ».

## 4. Reprendre des données existantes

Ancienne version : « ⬇ Sauvegarde (JSON) » → nouvelle version : « ⬆ Importer ». Les comptes PIN sont à recréer.

## 5. Bon à savoir

- Changer le mot de passe entreprise dans Firebase si un employé quitte l'entreprise.
- Sauvegardes régulières : « ⬇ Export Excel » et « ⬇ Sauvegarde (JSON) ».
- L'offre gratuite de Firebase suffit pour 3 postes ; une coupure Internet est tolérée (resynchronisation à la reconnexion).
