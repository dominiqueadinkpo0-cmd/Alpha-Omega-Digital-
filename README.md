# ALPHA OMÉGA DIGITAL — Site Web

Site vitrine premium pour ALPHA OMÉGA DIGITAL.

## Déploiement sur GitHub Pages

### 1. Activer GitHub Pages

Dans votre repo GitHub :
→ Settings → Pages → Source : **GitHub Actions**

### 2. Configurer les variables (optionnel)

Dans Settings → Secrets and variables → Actions → Variables :

| Variable | Description | Exemple |
|---|---|---|
| `VITE_BASE_PATH` | Chemin de base si sous-dossier | `/alpha-omega-digital` |
| `VITE_API_URL` | URL de votre API backend déployée | `https://api.votre-domaine.com` |

> Si vous utilisez un domaine personnalisé (ex: alphaomegadigital.com), laissez `VITE_BASE_PATH` vide (défaut : `/`).

### 3. Pousser le code

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/VOTRE-REPO.git
git push -u origin main
```

Le déploiement se lance automatiquement via GitHub Actions.

### 4. Backend API (optionnel)

Le site fonctionne en mode statique. Pour activer les fonctionnalités dynamiques (chatbot, devis, contact, blog), déployez le backend Express sur Railway, Render ou Heroku puis configurez `VITE_API_URL`.

## Développement local

```bash
pnpm install
pnpm run dev
```

## Stack

- React 18 + TypeScript
- Vite 7
- TailwindCSS 4
- Framer Motion
- React Query
