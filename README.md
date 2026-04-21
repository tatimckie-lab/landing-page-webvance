# Webvance — Landing Page Bâtiment

Landing page spécialisée pour cibler les **artisans, menuisiers, maçons, électriciens, plombiers et entreprises du bâtiment suisses** via des pubs Facebook/Instagram.

## 🎯 Objectif unique

Faire réserver un appel découverte de 15 min sur Calendly.
Tous les CTA pointent vers : `https://calendly.com/swiss-agency/webvance`

## 📐 Structure (copywriting AIDA)

1. **Hero** — Accroche choc + CTA principal + preuve sociale
2. **Douleurs** — 4 situations auxquelles les artisans s'identifient
3. **Solution** — 5 features spécifiques + mockup animé
4. **CTA intermédiaire** — Pour capturer ceux déjà convaincus
5. **Étude de cas** — Résultats chiffrés d'un client réel (Thomas B.)
6. **Processus** — 3 étapes ultra-simples
7. **Garanties** — 4 engagements pour rassurer
8. **FAQ** — 5 objections les plus fréquentes levées
9. **CTA final** — Urgence + tous les éléments rassurants
10. **Footer minimal**

## 🚀 Déploiement sur Vercel

Pareil que pour le site principal :

1. **Crée un nouveau repo GitHub** (ex: `webvance-batiment`)
2. **Push ce dossier** dedans via GitHub Desktop
3. Sur Vercel, **Import Git Repository** → sélectionne ce repo → Deploy
4. Tu obtiens une URL type `webvance-batiment.vercel.app`
5. Utilise cette URL dans tes pubs Meta

## 📊 Conseils pour tes pubs Meta

### Ciblage recommandé
- **Pays** : Suisse
- **Âge** : 30-60 ans
- **Centres d'intérêt** : Construction, Rénovation, Travaux, Artisanat, PME
- **Comportement** : Propriétaires de petite entreprise
- **Lieu de travail** : Construction / BTP / Artisanat

### Messages publicitaires recommandés
- "Artisan suisse ? Vos concurrents remplissent leur agenda grâce à leur site web. Pas vous ?"
- "En 3 à 7 jours, ayez un site qui ramène des devis qualifiés — 47 artisans suisses nous font confiance"
- "Vos chantiers dépendent encore du bouche-à-oreille ? Un site web vous donne des devis automatiquement"

### Suivi des conversions
Active **Meta Pixel** sur la landing pour tracker les clics vers Calendly.

## ✏️ Personnalisation rapide

### Changer l'étude de cas
Dans `index.html`, cherche `case-quote` et modifie le témoignage avec un vrai client quand tu en auras.

### Ajouter Meta Pixel (important pour les pubs)
Ajoute dans `<head>` de `index.html` le code de ton pixel Facebook.

### Changer le ciblage
Si tu veux adapter à un autre métier (ex: plombiers uniquement) :
- Change les mentions "artisans, menuisiers..." dans le hero
- Adapte les douleurs pour qu'elles soient spécifiques à leur métier
- Change l'image/exemple de l'étude de cas

## 🛠️ Tech

- HTML5 + CSS moderne + vanilla JS
- 0 framework, ultra léger (~25 KB gzippé)
- 100% responsive
- Optimisé pour la vitesse (important pour le Quality Score des pubs)
