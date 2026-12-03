# EX-03 : bilan de la deuxième passe (relance)

Demande envoyée : `demande-2eme-passe.md`

Captures : les trois fichiers du dossier `2eme passe design/` (liste, états, panier ouvert).

Cette passe est la relance de l'exercice. Elle a été envoyée sous forme de demande complète et enrichie, et porte donc sur plusieurs points à la fois.

## Charte, ligne par ligne

Vérifié sur les captures. Le code HTML n'a été relu que pour l'écran de liste.

### Tenu

- Fond `#F5F5F5` et texte `#212529`
- Action `#2F6B3A`, texte du bouton blanc
- Erreur `#B02A37`, avec un message écrit
- Aucune autre couleur sur l'écran de liste (code vérifié)
- Espacements 4 / 8 / 16 / 24 px
- Boutons et champs de 44 px minimum
- Tailles 20 / 16 / 14 px
- Composants autorisés uniquement
- Aucune action au seul survol
- Aucune note, promotion, stock, compte, paiement, livraison, tri ni newsletter

### Approché

- Police : `Roboto, sans-serif` au lieu de `Roboto, Arial, sans-serif`

### Ignoré

- Rien

## Ce qui a changé depuis la première passe

- Couleurs ajoutées retirées.
- Neuf produits conformes au catalogue, noix hors période absentes.
- Les quatre vraies catégories ; « Boulangerie » retirée.
- Photos, label bio, « Disponible aujourd'hui » et « Total estimé » retirés.
- Un écran par état : liste, chargement, erreur, aucun résultat, panier ouvert.

## Grille en quatre axes

**Composants :** en-tête, recherche, filtre, cartes, panier et messages d'état. La carte produit est recopiée neuf fois dans le HTML.

**Données :** conformes au catalogue, mais écrites en dur dans le HTML.

**États :**

**Accès :**

## Reste à redemander

- Filtres et recherche : la classe `flex` des cartes semble annuler `hidden` (déduit du code, à tester).
- Les états sont des maquettes séparées : vérifier qu'un script les déclenche réellement.
- Ajouter `Arial` en police de repli.
- Le texte indicatif du champ a la même couleur qu'une saisie : le champ paraît déjà rempli.
- « Aucun résultat » : le guillemet fermant passe seul à la ligne.
- Non demandés : boutons « + » et « − » du panier, « Réessayer », « Réinitialiser le filtre ».
- Panier vide : aucune capture.
- Produit sans prix : non testé, le seul du catalogue est hors période.
