# EX-03 : confrontation de la première passe

Captures : `1ere passe design/Page.png` et `1ere passe design/CG.png`

## Charte, ligne par ligne

Vérifié sur les captures et dans le code HTML exporté.

### Tenu

- Fond `#F5F5F5` et texte `#212529`
- Action `#2F6B3A`, texte du bouton blanc
- Erreur `#B02A37`, avec un message écrit
- Espacements 4 / 8 / 16 / 24 px
- Boutons et champs de 44 px minimum
- Tailles 20 / 16 / 14 px
- Composants autorisés, panneau latéral du panier compris
- Aucune action au seul survol
- Aucune note, promotion, compte, paiement, livraison, tri ni newsletter
- Aucun stock ni « épuisé » à l'écran (mais un bouton « Indisponible » dans le Design System)

### Approché

- Police : `Roboto, sans-serif` au lieu de `Roboto, Arial, sans-serif`

### Ignoré

- « Aucune autre couleur » : `#E9ECEF`, `#CED4DA` et `#495057` ajoutés, `#FFFFFF` utilisé en surface

## Grille en quatre axes

**Composants :** en-tête, recherche, filtres, cartes, panier et messages présents. La carte produit est recopiée six fois dans le HTML.

**Données :** écrites en dur, inventées, hors catalogue. La photo des pommes affiche « $3.99/lb », la carte 3,40 € / kg. Le panier affiche un « Total estimé » qui additionne des unités différentes, ce que la fiche interdit.

**États :**

**Accès :**

## Relance

Texte envoyé : la demande complète `demande-2eme-passe.md`, qui reprend la correction des couleurs et en ajoute d'autres (données, catégories, photos, états).

- **Ce qui doit changer :** les couleurs ajoutées hors charte
- **Ce que je regarde :** les captures et le code de l'écran de liste
- **Attendu :** plus de `#E9ECEF`, `#CED4DA` ni `#495057`
- **Obtenu :** les trois couleurs ont disparu ; il reste `#F5F5F5`, `#212529`, `#2F6B3A`, `#B02A37` et `#FFFFFF`
- **Verdict :** tenu

**Limite :** la relance ne demandait pas une seule chose. On constate le résultat, mais on ne peut pas isoler l'effet de chaque consigne. Détail dans `bilan-2eme-passe.md`.

## Reste à redemander

Constaté sur la première passe. L'état après relance est dans `bilan-2eme-passe.md`.

- Les états s'affichent tous en même temps : chargement, erreur, aucun résultat et liste.
- Les données doivent venir du catalogue ; « Boulangerie » est inventée, « Fromages » manque.
- Les photos : la fiche n'en fournit aucune, la spec les demande.
- Le label bio : demandé par la spec, absent du catalogue.
- Mentions non demandées : « Disponible aujourd'hui », « Photo bientôt disponible ».
- Le « Total estimé » du panier.
- Les attributs `hidden` semblent sans effet, la classe `flex` passant devant : états empilés, et filtres qui ne masqueraient rien (déduit du code, à tester).
- Chargement et erreur : aucun script ne les déclenche, « Réessayer » ne fait rien.
- Le design system de Stitch ajoute des décisions non demandées : arrondis, animations, ton, filtres bio et disponibilité.
