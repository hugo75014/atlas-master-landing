# Atlas Master — Landing Page

Landing page officielle d'**Atlas Master**, l'agent IA autonome qui réserve à la place de vos clients.

🔗 **Site en ligne** : https://kt6rgp435pphd.space.minimax.io

---

## 🎯 À propos

Cette landing page présente Atlas Master comme un outil business :
- **Comprendre** la demande d'un client en langage naturel
- **Agir** dans le parcours de réservation (clic, remplissage, exploration)
- **Vérifier** que la réservation a réellement été confirmée
- **Récupérer** une partie des réservations perdues à cause des frictions

Le message central est orienté **bénéfice business** : moins de frictions, moins d'abandons, potentiellement +20-25% de réservations supplémentaires.

---

## 🛠 Stack technique

- **HTML5** sémantique (1 fichier unique)
- **CSS3** moderne — variables CSS, glassmorphism, gradients, animations
- **JavaScript vanilla** — IntersectionObserver, calculatrice interactive
- **Typographie** : Manrope (Google Fonts) + JetBrains Mono
- **Assets** : image de fond générée programmatiquement (Python + PIL)
- **Aucun build step** — prêt à servir tel quel

### Performance

- **Lighthouse cible** : 95+ sur tous les axes
- **Taille totale** : ~92 KB HTML + 30 KB d'images
- **Image hero** : WebP (25 KB) + JPG fallback (107 KB)
- **Aucun framework JS** — pas de React/Vue/jQuery
- **Fonts** : préconnect + display=swap pour éviter le FOIT

---

## 📁 Structure

```
atlas-landing/
├── index.html              # Page complète (HTML + CSS + JS embarqués)
├── assets/
│   ├── hero-bg.webp        # Image de fond hero (WebP, 25 KB)
│   ├── hero-bg.jpg         # Fallback JPG (107 KB)
│   └── hero-bg-mobile.webp # Version mobile (8 KB)
└── README.md
```

---

## 🚀 Démarrage local

### Option 1 : Python (recommandé)

```bash
cd atlas-landing
python3 -m http.server 8000
# Ouvrir http://localhost:8000
```

### Option 2 : Node.js

```bash
npx serve atlas-landing
# Ouvrir l'URL affichée
```

### Option 3 : Ouverture directe

Double-cliquer sur `index.html` ne fonctionnera pas correctement à cause des restrictions CORS du navigateur. Utilisez un serveur HTTP.

---

## 🎨 Direction artistique

| Élément | Valeur |
|---|---|
| Fond principal | `#0A1628` → `#050B14` (gradient) |
| Accent primaire | `#3B9EFF` (cyan) |
| Accent secondaire | `#A3E635` (lime) |
| Glass | `rgba(255,255,255,0.04-0.07)` + `backdrop-filter: blur(20-28px)` |
| Police titres | Manrope 800 |
| Police corps | Inter 400-500 |

Le **glassmorphism** est l'élément visuel central : toutes les cartes utilisent un fond très transparent, des bordures blanches translucides, et un blur pour laisser voir le fond abstrait derrière.

---

## 📐 Sections (18 au total)

### Message business
1. Hero — "Un agent qui réserve à la place de vos clients"
2. **Le problème** — "Vous ne perdez pas des clients. Vous perdez des réservations."
3. **Comparaison parcours** — Sans/Avec Atlas Master
4. **Le bénéfice** — +20-25% de réservations potentielles
5. **Comment le gain est créé** — 4 cards
6. **Calculatrice interactive** — Simulation en direct
7. **Ce n'est pas un chatbot** — Comparaison flux
8. **Le temps** — <20s accueil → confirmation
9. **Avant / Après** — Comparaison détaillée
10. **Ce que vous gagnez** — 5 bénéfices
11. **Vous avez déjà les visiteurs**
12. **Un client est prêt à réserver** — Histoire de Marie

### Sections techniques
13. Ce que fait l'agent (6 features)
14. Démonstration (timeline interactive)
15. Comment ça marche (3 étapes)
16. Preuve (167 tests · <20s · 100% · 0)
17. Fiabilité (6 garanties)
18. Installation (snippet de code)

---

## ✏️ Personnalisation

### Modifier les couleurs

Toutes les couleurs sont dans `:root` au début du `<style>` :

```css
:root {
  --cyan: #3B9EFF;
  --lime: #A3E635;
  --bg-deep: #050B14;
  --ink: #FFFFFF;
  /* ... */
}
```

### Modifier la calculatrice

Le calcul est dans le `<script>` en bas du fichier :

```js
function recalc() {
  const n = parseInt(input.value, 10) || 0;
  const low = n * 1.20;   // +20%
  const high = n * 1.25;  // +25%
  // ...
}
```

### Remplacer l'image de fond

L'image `assets/hero-bg.webp` a été générée avec Python. Pour la régénérer :

```python
from PIL import Image, ImageDraw, ImageFilter
import random, math

# (voir le script de génération original)
```

---

## 🌐 Déploiement

Compatible avec tous les hébergeurs statiques :
- **Cloudflare Pages**
- **Vercel**
- **Netlify**
- **GitHub Pages**
- **AWS S3 + CloudFront**
- **OVH / Gandi / Infomaniak**

Aucune configuration particulière nécessaire — il suffit d'uploader le contenu du dossier.

---

## 📜 Licence

© Atlas Master — Tous droits réservés.

Code de la landing page : propriété d'Atlas Master.
Contenu rédactionnel : propriété d'Atlas Master.
Image de fond : générée programmatiquement, libre de droits.

---

## 🔗 Liens utiles

- **Démo en ligne** : https://kt6rgp435pphd.space.minimax.io
- **Démonstration produit** : https://reservation.atlasflash.com/demo
- **Documentation API** : https://reservation.atlasflash.com/docs

---

**Note sur les chiffres** : Les pourcentages `30%+` (friction moyenne) et `+20-25%` (réservations supplémentaires potentielles) sont présentés comme des **estimations indicatives**, pas comme des garanties. Les résultats réels dépendent du secteur, du parcours, du taux d'abandon initial et du comportement des clients. Le projet n'invente aucune étude ou benchmark.
