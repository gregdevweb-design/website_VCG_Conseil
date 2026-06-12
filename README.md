# Site web VCG Conseil

Site vitrine statique (HTML/CSS/JS, zéro dépendance) pour **VCG Conseil** — Adeline Verot, conseil en gestion et organisation à Teyran / Montpellier.

L'étude de marché complète qui a guidé le positionnement est dans [ETUDE-MARCHE.md](ETUDE-MARCHE.md).

## Lancer en local

```
python -m http.server 4173
```

Puis ouvrir http://localhost:4173

## À valider avec la cliente avant mise en ligne

- [ ] **« 20 ans d'expérience »** (carte du hero) — chiffre à confirmer avec Adeline Verot (la marque V.C.G. Conseil remonte à 2007, parcours antérieur en gestion probable).
- [ ] **Email** : remplacer `contact@vcg-conseil.fr` (2 occurrences dans `index.html` : coordonnées + action du formulaire FormSubmit).
- [ ] **Téléphone** : remplacer `06 00 00 00 00` (placeholder).
- [ ] **Photos** : les images Unsplash sont des placeholders, à remplacer idéalement par de vraies photos d'Adeline (la photo « portrait » de la section À propos en priorité — pour un consultant indépendant, l'incarnation est l'argument n°1).
- [ ] **Nom de domaine** : vérifier la disponibilité de `vcg-conseil.fr` et mettre à jour la balise `<link rel="canonical">` + le JSON-LD si différent.
- [ ] **Formulaire** : FormSubmit nécessite une validation par email au premier envoi (l'adresse réelle recevra un lien de confirmation).

## Actions hors-site recommandées (cf. étude de marché)

1. Créer la **fiche Google Business Profile** (catégorie « Consultant en gestion ») — la faille n°1 des concurrents locaux est l'absence d'avis Google.
2. Créer la **page LinkedIn entreprise** VCG Conseil.
3. Inscrire l'entreprise sur les annuaires locaux avec un NAP (nom/adresse/téléphone) strictement identique au site.
4. Demander un avis Google à chaque client satisfait dès les premières missions.

## Structure

```
index.html        — page unique (hero, stats, à propos, services, méthode, pourquoi, zone, contact)
css/style.css     — styles (palette vert profond / crème / laiton, fonts Fraunces + Inter)
js/main.js        — menu mobile, header sticky, animations d'apparition
ETUDE-MARCHE.md   — étude de marché concurrence Montpellier/Hérault
```

## Déploiement

Site 100 % statique : déployable tel quel sur GitHub Pages, Netlify, Vercel ou n'importe quel hébergement mutualisé (OVH, etc.).
