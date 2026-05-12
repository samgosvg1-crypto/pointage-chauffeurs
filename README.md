# Pointage Chauffeurs — Cloud Ready

Application de pointage des chauffeurs avec base de données PostgreSQL sur le cloud.

## Architecture Cloud

```
├── Frontend (Vercel / Render Static)
│   └── React + Tailwind + Axios
│
├── Backend API (Render Web Service)
│   └── Express + Node.js
│
└── Database (Neon PostgreSQL)
    └── PostgreSQL 15+
```

## Déploiement Rapide (Render + Neon)

### Étape 1 : Créer la base de données Neon

1. Allez sur [neon.tech](https://neon.tech)
2. Créez un compte gratuit
3. Créez un nouveau projet → **PointageDB**
4. Copiez la **Connection String** :
   ```
   postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/pointage?sslmode=require
   ```

### Étape 2 : Déployer le Backend sur Render

1. Allez sur [render.com](https://render.com)
2. Connectez votre repo GitHub
3. Créez un **New Web Service**
4. Configuration :
   - **Runtime** : Node
   - **Build Command** : `npm install && npm run build`
   - **Start Command** : `npm start`
   - **Plan** : Free
5. Ajoutez la variable d'environnement :
   ```
   DATABASE_URL = postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/pointage?sslmode=require
   ```
6. Cliquez sur **Deploy**

### Étape 3 : Déployer le Frontend sur Render (Static Site)

1. Sur Render, créez un **New Static Site**
2. Même repo GitHub
3. Configuration :
   - **Build Command** : `npm install && npm run build`
   - **Publish Directory** : `dist`
4. Ajoutez la variable d'environnement :
   ```
   VITE_API_URL = https://votre-backend.onrender.com/api
   ```
5. Cliquez sur **Deploy**

### Étape 4 : Tester

- Frontend : `https://votre-frontend.onrender.com`
- API : `https://votre-backend.onrender.com/api/health`

## Développement Local

```bash
# 1. Installer les dépendances
npm install

# 2. Créer le fichier .env
cp .env.example .env

# 3. Lancer le backend + frontend
npm run dev
```

## Variables d'Environnement

| Variable | Description | Exemple |
|----------|-------------|---------|
| `DATABASE_URL` | URL PostgreSQL | `postgresql://...` |
| `VITE_API_URL` | URL de l'API pour le frontend | `https://api.example.com/api` |
| `PORT` | Port du serveur | `3001` |

## API Endpoints

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/health` | Vérifier l'état |
| GET | `/api/workers` | Liste des ouvriers |
| POST | `/api/workers` | Ajouter un ouvrier |
| PUT | `/api/workers/:id` | Modifier un ouvrier |
| DELETE | `/api/workers/:id` | Supprimer un ouvrier |
| POST | `/api/workers/reorder` | Réorganiser |
| GET | `/api/attendance/:workerId/:month/:year` | Obtenir la présence |
| POST | `/api/attendance` | Enregistrer une journée |
| GET | `/api/attendance/:workerId/:month/:year/total` | Total des jours |
