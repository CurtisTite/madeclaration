# Ma Déclaration & Mon Comptable — MVP (v1)

Plateforme web pour les entrepreneurs de l'UEMOA : diagnostic fiscal/comptable
avant la déclaration d'existence, puis mise en relation avec un expert-comptable.

## Ce qui est livré dans cette première version

- **`index.html`** — Landing page complète (hero avec jauge de conformité,
  pourquoi nous, comment ça marche, avantages, avis clients, FAQ, CTA, footer).
- **`declaration.html`** — Module 1 « Ma Déclaration » : assistant pas-à-pas de
  10 questions (pays, secteur, activité, CA, salariés, export, TVA, emprunt,
  associés, local commercial), avec barre de progression, puis un écran de
  diagnostic (risques, points d'attention, obligations, prochaines étapes,
  recommandation de consulter un expert si le profil le justifie).
- **`css/`** — `style.css` (tokens + mise en page), `components.css`
  (assistant, badges, forfaits, ressources), `animations.css` (discrètes),
  `responsive.css` (mobile/tablette/desktop/grand écran).
- **`js/`** — `navigation.js` (menu mobile + FAQ), `app.js` (jauge, révélation
  au scroll), `assistant.js` (logique complète du diagnostic).
- **`data/ci.json`** et **`data/senegal.json`** — régimes fiscaux, seuils de
  chiffre d'affaires, taux et obligations pour la Côte d'Ivoire et le Sénégal.

⚠️ Les seuils et taux fiscaux sont **indicatifs et simplifiés** (résumés de
sources publiques début 2026). Ils sont clairement présentés comme tels dans
l'outil et doivent être confirmés auprès de la DGI / DGID ou d'un
expert-comptable avant toute décision réelle.

## Comment tester en local

Comme le diagnostic embarque directement ses données (voir note dans
`assistant.js`), vous pouvez ouvrir `index.html` **directement dans un
navigateur**, sans serveur. Si vous préférez servir les fichiers `data/*.json`
via `fetch()` plus tard (recommandé une fois un backend branché), lancez un
petit serveur local, par exemple :

```bash
npx serve .
# ou
python3 -m http.server 8080
```

## Pas encore livré (prochaines étapes)

- `comptable.html` — Module 2 : forfaits Starter / Business / Premium.
- `ressources.html` — Module 3 : marketplace de modèles (Excel, audit,
  finance, fiscalité…), avec `cards.js` et `download.js` déjà réservés dans
  l'architecture.
- `dashboard.html` — tableau de bord (sidebar, KPI, échéances, historique).
- `contact.html`.
- Persistance réelle des réponses (aujourd'hui non sauvegardées entre visites).
- Intégration Firebase/Supabase, authentification, paiement Mobile Money /
  carte, back-office, CRM — prévus par l'architecture mais hors périmètre MVP.

## Architecture pensée pour évoluer

Le code est volontairement en HTML/CSS/JS vanilla, sans framework ni
dépendance, pour rester compatible GitHub Pages / Netlify et facile à
reprendre avec Firebase, Supabase, Node.js ou une base SQL par la suite.
