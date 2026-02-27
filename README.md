# Page Politique de confidentialité Tanamo

Page statique hébergeable sur **Vercel** (ou tout hébergeur de fichiers statiques).

## Déploiement sur Vercel

### Option A : même dépôt Tanamo

1. Va sur [vercel.com](https://vercel.com) et connecte ton dépôt GitHub **Tanamo**.
2. Lors de l’import du projet, définis le **Root Directory** sur `privacy-page` (au lieu de la racine).
3. Laisse le framework sur **Other** (ou **Static HTML**) — Vercel détectera un site statique.
4. Déploie. L’URL sera du type : `https://tanamo-privacy-xxx.vercel.app` (ou un domaine personnalisé si tu en configures un).

### Option B : dépôt dédié

1. Crée un dépôt (ex. `tanamo-privacy`) et copie uniquement le contenu du dossier `privacy-page` (notamment `index.html` et `vercel.json`) à la racine.
2. Connecte ce dépôt à Vercel et déploie.
3. Tu peux utiliser un domaine personnalisé (ex. `politique.tanamo.fr`) dans les réglages du projet Vercel.

## Lien dans l’app

Dans l’app mobile Tanamo, pointe vers cette URL pour la page « Politique de confidentialité » (écran légal, paramètres, etc.).
