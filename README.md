# LucioleAI · Landing page (liste d'attente)

Page statique (HTML/CSS/JS, sans build) pour rejoindre la liste d'attente de LucioleAI.

## Voir en local

```bash
python3 -m http.server 4321
```

Puis ouvrir http://localhost:4321.

## Mettre en ligne

N'importe quel hébergeur statique : Netlify, Vercel, GitHub Pages, OVH…
Il suffit de servir ce dossier tel quel.

## Liste d'attente

Les inscriptions sont envoyées à un Google Sheet via Google Apps Script.
L'adresse du script est dans `index.html`, constante `WAITLIST_ENDPOINT`.

- Chaque inscription ajoute une ligne (date, e-mail, formulaire d'origine, page) dans l'onglet « Inscrits ».
- Les doublons sont ignorés.
- Si vous modifiez le script : Apps Script > Déployer > Gérer les déploiements > Modifier > Nouvelle version.

## Structure

- `index.html` : toute la page (styles et script inclus)
- `assets/` : logo, favicons, image de partage, avatars des 13 agents
