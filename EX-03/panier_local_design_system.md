---
name: "Panier Local"
description: "Système de design chaleureux et accessible de style marché pour la recherche de produits locaux et la gestion du panier."
---

## Overview

Panier Local adopte un style « marché » chaleureux, direct et lisible, conçu pour deux profils : les habitués qui vont vite et les nouveaux venus qui découvrent les producteurs du coin. L'interface privilégie la clarté immédiate, la photo du produit en premier sur chaque carte, un contraste WCAG AA rigoureux et des cibles tactiles d'au moins 44 px.

## Colors

La palette repose sur un fond neutre clair (`#F5F5F5`), un texte sombre très lisible (`#212529`), un vert marché franc pour toutes les actions (`#2F6B3A`) et un rouge d'erreur explicite (`#B02A37`), toujours accompagné d'un message écrit.

```yaml
colors:
  background: "#F5F5F5"
  on-background: "#212529"
  surface: "#FFFFFF"
  on-surface: "#212529"
  surface-container: "#E9ECEF"
  on-surface-variant: "#495057"
  primary: "#2F6B3A"
  on-primary: "#FFFFFF"
  error: "#B02A37"
  on-error: "#FFFFFF"
  outline: "#CED4DA"
```

## Typography

La typographie utilise exclusivement `Roboto` (avec repli `Arial, sans-serif`) à trois échelles strictes : titre à 20 px gras, texte courant à 16 px et texte d'aide à 14 px.

```yaml
typography:
  title-md:
    fontFamily: "Roboto"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Roboto"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md-bold:
    fontFamily: "Roboto"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  helper-sm:
    fontFamily: "Roboto"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  helper-sm-bold:
    fontFamily: "Roboto"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

L'approche est mobile-first (360 px) puis desktop. Sur mobile, les filtres restent toujours visibles au-dessus de la liste de produits. Les espacements utilisent uniquement les valeurs 4, 8, 16 et 24 px. Tous les boutons et champs mesurent au minimum 44 px de hauteur.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  touch: 44px
```

## Elevation & Depth

Les cartes produits, l'en-tête et le panneau latéral du panier se détachent du fond `#F5F5F5` grâce à une surface blanche (`#FFFFFF`) et une bordure nette à faible contraste (`#CED4DA`), sans ombres lourdes ni effets de flou.

## Shapes

Les coins arrondis sont doux et réguliers pour évoquer un étal de marché accueillant : 8 px pour les boutons, champs et cartes, et pill (`9999px`) pour les filtres ou pastilles de quantité.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Les transitions restent sobres et rapides : retour immédiat sur les boutons et filtres, et ouverture fluide du panneau latéral du panier.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Le ton est chaleureux, simple et concret, en français. Les libellés d'action utilisent des verbes clairs (« Ajouter au panier », « Réinitialiser les filtres »). Les messages d'erreur expliquent toujours la situation par écrit avec une action de reprise.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Alert** → `@components/alert.html` — `alert-info`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Drawer** → `@components/drawer.html` — `drawer-left`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`

## Do's and Don'ts

- **Composants autorisés uniquement** : Champ de recherche, Filtres (catégorie/nature, disponibilité, label bio), Liste de produits (photo en premier, nom, producteur, prix avec unité), Panier (accès dans l'en-tête, panneau latéral mis à jour en direct), Message d'état (aucun résultat, chargement, erreur, photo absente, nom très long).
- **Interdits absolus** : aucune note, étoile ou avis ; aucune promotion ou prix barré ; aucune mention de stock ou « épuisé » ; aucun compte ni connexion ; aucun paiement ni livraison ; aucun tri ni newsletter ; aucune action accessible uniquement au survol.
