# 🚀 Guide de Déploiement : Vercel + Supabase

## 📋 Étape 1 : Créer un compte Supabase (Base de données PostgreSQL)

### 1.1 Inscription
1. Aller sur **https://supabase.com**
2. Cliquer sur **"Start your project"**
3. Se connecter avec GitHub (recommandé)

### 1.2 Créer un projet
1. Cliquer sur **"New Project"**
2. Remplir :
   - **Nom** : `fodio-terrain-db`
   - **Mot de passe** : Choisir un mot de passe fort (LE NOTER !)
   - **Région** : West Europe (ou proche de vous)
3. Cliquer sur **"Create new project"**
4. Attendre ~2 minutes (création du projet)

### 1.3 Récupérer les identifiants
1. Aller dans **Settings** → **Database**
2. Copier les valeurs :
   - **Connection string (URI)** avec `?pgbouncer=true` à la fin

```
postgresql://postgres.xxxxx:PASSWORD@aws-0-eu-west-1.pooler.supabase.com:5432/postgres?pgbouncer=true
```

---

## 📋 Étape 2 : Préparer le repository GitHub

### 2.1 Créer le repository
1. Aller sur **https://github.com/new**
2. Nom : `fodio-terrain`
3. Public ou Private
4. Cliquer sur **"Create repository"**

### 2.2 Pousser le code
```bash
# Sur votre ordinateur
git init
git add .
git commit -m "Initial commit FODIO TERRAIN"
git branch -M main
git remote add origin https://github.com/VOTRE-USER/fodio-terrain.git
git push -u origin main
```

---

## 📋 Étape 3 : Déployer sur Vercel

### 3.1 Inscription
1. Aller sur **https://vercel.com**
2. Cliquer sur **"Sign Up"**
3. Choisir **"Continue with GitHub"**

### 3.2 Importer le projet
1. Cliquer sur **"Add New..."** → **"Project"**
2. Sélectionner le repository `fodio-terrain`
3. Cliquer sur **"Import"**

### 3.3 Configurer les variables d'environnement
Avant de déployer, ajouter les variables :

**Dans la section "Environment Variables" :**

| Variable | Valeur |
|----------|--------|
| `DATABASE_URL` | `postgresql://postgres.xxxxx:PASSWORD@aws-0-eu-west-1.pooler.supabase.com:5432/postgres?pgbouncer=true` |
| `DIRECT_DATABASE_URL` | `postgresql://postgres.xxxxx:PASSWORD@aws-0-eu-west-1.pooler.supabase.com:5432/postgres` |

**⚠️ Important :** Remplacer `PASSWORD` par votre mot de passe Supabase

### 3.4 Déployer
1. Cliquer sur **"Deploy"**
2. Attendre 2-5 minutes
3. ✅ **Terminé !**

---

## 📋 Étape 4 : Initialiser la base de données

### Option A : Via Vercel Dashboard
1. Aller dans votre projet Vercel
2. **Settings** → **Environment Variables**
3. Vérifier que les variables sont bien définies

### Option B : Via Prisma
1. En local, avec les mêmes variables d'environnement :
```bash
npx prisma db push
```

---

## 📋 Étape 5 : Importer les données

### 5.1 Ouvrir l'application
- Vercel fournit une URL : `https://fodio-terrain.vercel.app`

### 5.2 Importer le CSV
1. Cliquer sur le bouton **"Importer"**
2. Sélectionner le fichier `FODIO_TERRAINSVF.csv`
3. Cocher **"Remplacer les données existantes"**
4. Cliquer sur **"Importer"**

---

## ✅ Résumé

| Service | Rôle | Prix |
|---------|------|------|
| **GitHub** | Stockage du code | Gratuit |
| **Vercel** | Hébergement Next.js | Gratuit |
| **Supabase** | Base PostgreSQL | Gratuit (500MB) |

## 🔗 URLs

- **Application** : `https://fodio-terrain.vercel.app`
- **Supabase Dashboard** : `https://supabase.com/dashboard`
- **Vercel Dashboard** : `https://vercel.com/dashboard`

---

## 🛠️ Dépannage

### Erreur : "Can't reach database server"
→ Vérifier les variables `DATABASE_URL` dans Vercel

### Erreur : "P1001: Can't reach database server"
→ Utiliser l'URL avec `pooler.supabase.com` (pas `db.`)

### Build failed
→ Vérifier que `prisma generate` est dans le buildCommand

---

## 📞 Support

- **Vercel Docs** : https://vercel.com/docs
- **Supabase Docs** : https://supabase.com/docs
- **Prisma Docs** : https://pris.ly/d/prisma-schema
