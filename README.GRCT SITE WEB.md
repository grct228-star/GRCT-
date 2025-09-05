
# GRCT — Site prêt à déployer

Contenu du dossier:
- index.html
- styles.css
- script.js
- /assets (images placeholders)

## Comment déployer sur Netlify (pas à pas)

1. Va sur https://app.netlify.com/ et crée un compte gratuit:
   - Clique sur **Sign up**.
   - Tu peux te connecter avec Google, GitHub, ou utiliser ton email.
   - Confirme ton adresse email si Netlify t'envoie un message.

2. Une fois connecté:
   - Clique sur **Add new site** → **Deploy manually**.
   - Glisse-dépose le fichier ZIP `grct_site.zip` (ou le dossier décompressé) directement dans l'interface.
   - Netlify va déployer et te donner une URL du type `https://awesome-name.netlify.app`.

3. Si tu veux un nom personnalisé:
   - Dans le panneau du site, va dans **Site settings** → **Change site name** et choisis un nom court disponible.
   - Pour utiliser un nom de domaine acheté (ex: grct.tg), va dans **Domain management** → **Add custom domain** et suis les instructions.

## Rendre le site visible sur Google

1. Va sur **Google Search Console** (https://search.google.com/search-console) et connecte-toi avec ton compte Google.
2. Clique sur **Add property** → choisis **URL prefix** et colle l'URL Netlify (ex: https://your-site.netlify.app).
3. Google propose plusieurs méthodes de vérification. La plus simple pour un site Netlify:
   - Utilise l'outil **URL Inspection** (colle l'URL) puis clique sur **Request indexing** pour demander l'indexation de la page d'accueil.
4. Surveille l'état dans Search Console → Coverage / Sitemaps. Tu peux soumettre aussi un `sitemap.xml` si tu en crées un.

## Remarques et options supplémentaires
- Formulaire: le fichier `script.js` utilise `mailto:`. Pour récolter les messages via Netlify, tu peux utiliser Netlify Forms ou Formspree — je peux te fournir la configuration si tu veux.
- Images: remplace les images dans `/assets` par vos visuels (affiches, photos de tournage).
- Si tu veux, je peux t'aider pas à pas pendant la création du compte Netlify (je te guide à chaque étape ici pendant que tu fais) — je **ne peux pas** créer le compte à ta place pour des raisons de sécurité.
