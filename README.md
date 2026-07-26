# Camp Zéro — version comptes + serveur

Jeu de gestion RPG (survie zombie) avec comptes utilisateurs et sauvegarde
côté serveur, prêt à déployer sur **Vercel**, avec **Supabase** pour
l'authentification et la base de données (les deux ont un plan gratuit
largement suffisant pour ce projet).

## 1. Créer le projet Supabase

1. Va sur [supabase.com](https://supabase.com) et crée un compte / projet
   (choisis une région proche de toi).
2. Une fois le projet créé, ouvre **SQL Editor** (menu de gauche) →
   **New query**, colle le contenu du fichier `supabase/schema.sql` de ce
   dossier, et clique sur **Run**. Ça crée la table `saves` qui stocke une
   sauvegarde par utilisateur, avec la sécurité qui empêche un utilisateur
   de lire la sauvegarde d'un autre.
3. Va dans **Project Settings → API**. Note deux valeurs :
   - **Project URL**
   - **anon public key**
4. (Optionnel, pour tester plus vite) Dans **Authentication → Providers →
   Email**, tu peux désactiver "Confirm email" pendant les tests, pour ne
   pas avoir à valider chaque compte par mail. Pense à le réactiver avant
   un vrai lancement public.

## 2. Tester en local (optionnel mais recommandé)

```bash
npm install
cp .env.local.example .env.local
# édite .env.local et colle tes deux valeurs Supabase
npm run dev
```

Ouvre [http://localhost:3000](http://localhost:3000), crée un compte,
vérifie que le jeu se lance et que "Sauvegardé — HH:MM" apparaît dans
l'onglet Vue d'ensemble.

## 3. Déployer sur Vercel

1. Mets ce dossier dans un dépôt GitHub (créé un nouveau repo, `git init`,
   `git add .`, `git commit -m "Camp Zéro"`, `git push`).
2. Va sur [vercel.com](https://vercel.com), **Add New → Project**, importe
   ton dépôt GitHub.
3. Dans **Environment Variables**, ajoute les deux mêmes variables que dans
   `.env.local` :
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Clique sur **Deploy**. Après une minute ou deux, Vercel te donne une URL
   du type `camp-zero.vercel.app` — c'est ton jeu, en ligne, avec comptes.

## 4. Pour la suite

- Chaque fois que tu modifies le code et que tu fais `git push`, Vercel
  redéploie automatiquement.
- La sauvegarde se fait automatiquement à chaque action de jeu (jour
  suivant, artisanat, changement de rôle...), directement en base.
- Les boutons "Exporter / Importer (.json)" restent disponibles comme
  sauvegarde de secours, indépendants du compte.

## Structure du projet

```
app/
  layout.js        → structure HTML générale + polices
  globals.css       → tout le style visuel du jeu
  page.js           → bascule entre écran de connexion et jeu
  AuthForm.js        → formulaire de connexion / création de compte
  Game.js            → le jeu lui-même (logique + interface)
lib/
  supabaseClient.js → connexion au projet Supabase
supabase/
  schema.sql        → à exécuter une fois dans Supabase
```
