# EX-06 - Deux capteurs, une correction

Pas de voisin disponible : audit de mon propre écran (copie de `EX-05/proto` dans `rendu/`), servi en HTTP.

## Sorties des capteurs

**Lighthouse, Accessibilité** : 100 sur les trois pages.

**html-validate 11.25.0**, avant correction :

```text
recherche-produits/RechercheProduits.html
   77:6  error  Landmarks must have a non-empty and unique accessible name (aria-label or aria-labelledby)  unique-landmark
  342:8  error  Landmarks must have a non-empty and unique accessible name (aria-label or aria-labelledby)  unique-landmark

✖ 2 problems (2 errors, 0 warnings)
```

## La correction

- **Défaut** : deux repères « en-tête » sans nom pour les distinguer.
- **Où** : `rendu/recherche-produits/RechercheProduits.html`, ligne 342.
- **Changement** : le `<header>` du panneau panier devient une `<div>` (ouverture ligne 342, fermeture ligne 350).
- **Après** : un lecteur d'écran n'a plus qu'un seul en-tête, celui de la page. Le panneau reste annoncé par son titre « Votre panier ». L'affichage ne change pas.
- **Pourquoi celle-ci** : c'est la seule règle d'accessibilité remontée (par html-validate ; Lighthouse n'a rien signalé). La ligne 77 est le vrai en-tête de la page, c'est donc la ligne 342 qu'il faut changer.

Vérification : html-validate relancé après correction, aucune erreur.

## Ce que les capteurs n’ont pas vu

Quand j’ouvre le panier depuis « Aucun résultat », la touche `Échap` ne le ferme pas et le focus passe derrière le panneau, alors qu’une personne au clavier devrait rester dans le panier et pouvoir le fermer.
