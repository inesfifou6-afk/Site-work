# Ce qu'on dit de moi — site de témoignages

Petit site Vue.js qui affiche des photos et des commentaires de plusieurs
personnes, façon tableau de liège avec des photos "épinglées".

## Structure du projet

```
testimonials-site/
├── src/
│   ├── data/
│   │   └── testimonials.js   ← les 10 témoignages (nom, rôle, photo, commentaire)
│   ├── components/
│   │   └── TestimonialCard.vue  ← la carte "photo épinglée"
│   ├── App.vue                  ← page principale (titre + grille)
│   ├── main.js
│   └── style.css                ← couleurs, polices, fond
├── index.html
├── vercel.json
└── package.json
```

## Modifier les témoignages

Tout se passe dans **`src/data/testimonials.js`**. Chaque entrée ressemble à
ça :

```js
{
  id: 1,
  name: "Clotilde K.",
  role: "Chargée de clientèle",
  photo: "https://i.pravatar.cc/300?img=5",
  comment: "Une personne sérieuse et à l'écoute...",
  rotation: -4,
}
```

- **name** : le nom affiché au-dessus du commentaire.
- **role** : petit texte optionnel sous le nom (tu peux le laisser vide `""`).
- **photo** : une URL d'image, ou un chemin vers une image que tu ajoutes
  toi-même dans `public/photos/` (ex. `photo: "/photos/clotilde.jpg"`).
- **comment** : le texte du commentaire.
- **rotation** : petite inclinaison en degrés pour l'effet "photo épinglée"
  (entre -6 et 6, c'est suffisant).

Tu peux ajouter, supprimer ou réordonner des entrées librement — le site
s'adapte automatiquement (grille responsive).

### Utiliser tes propres photos

1. Crée un dossier `public/photos/`.
2. Mets tes images dedans (ex. `public/photos/ibrahim.jpg`).
3. Dans `testimonials.js`, mets `photo: "/photos/ibrahim.jpg"`.

## Lancer le projet en local

```bash
npm install
npm run dev
```

Le site sera accessible sur `http://localhost:5173`.

## Déployer sur Vercel

**Option 1 — via le site Vercel (le plus simple) :**

1. Mets ce dossier sur GitHub (crée un dépôt, `git init`, `git add .`,
   `git commit -m "premier commit"`, puis pousse-le sur GitHub).
2. Va sur [vercel.com](https://vercel.com), connecte-toi avec ton compte
   GitHub.
3. Clique sur **New Project**, choisis ton dépôt.
4. Vercel détecte automatiquement Vite/Vue — laisse les réglages par défaut
   (build command `npm run build`, output `dist`, déjà configurés dans
   `vercel.json`).
5. Clique sur **Deploy**. Ton site sera en ligne en 1-2 minutes avec une
   URL du type `ton-projet.vercel.app`.

**Option 2 — via la ligne de commande :**

```bash
npm install -g vercel
vercel login
vercel --prod
```

Suis les instructions à l'écran (choisir le compte, le nom du projet, etc.).
À chaque fois que tu relances `vercel --prod`, ça republie la dernière
version.

## Personnalisation rapide

- **Titre de la page** : `src/App.vue`, dans `<h1>Ce qu'on dit de moi</h1>`.
- **Sous-titre** : juste en dessous, dans `<p class="subtitle">`.
- **Couleurs** : `src/style.css`, tout en haut dans `:root` (variables
  `--cork-dark`, `--cream`, `--pin-gold`, etc.).
- **Titre de l'onglet du navigateur** : `index.html`, balise `<title>`.
