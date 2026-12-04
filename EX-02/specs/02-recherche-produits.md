## Bloc 1 — Surface produit

- Écran : recherche de produits Panier Local (champ de recherche, filtres, liste, panier dans l'en-tête).
- Chaque produit montre : photo, nom, producteur, prix avec son unité.
- La recherche porte sur le nom ou la nature du produit.
- Filtres : catégorie/nature, disponibilité, label bio.
- Ajouter un produit ouvre le panier dans un panneau latéral qui se MAJ au fur et à mesure.

## Bloc 2 — Contexte d'usage

- Public : habitués qui vont vite et nouveaux venus qui découvrent.
- Mobile-first (360 px), desktop ensuite.
- Sur mobile, les filtres sont au-dessus de la liste, toujours visibles.
- États à prévoir : aucun résultat, chargement, erreur, cas limites (produit épuisé, nom très long, photo absente).

## Bloc 3 — Contraintes et goût

- Contraste AA, cibles tactiles d'au moins 44 px.
- Style « marché », chaleureux.
- À exclure : paiement, tri, comptes, newsletter.
- Sur une carte produit, la photo est vue en premier.

## Croquis A — retenu
```
+--------------------------------+  360 px - HAUT
| Panier Local       [Panier (2)]|
| [ Rechercher un produit...    ]|
| [Catégorie] [Dispo] [Bio]      |
+--------------------------------+
| ▓▓▓▓▓▓▓▓▓▓▓▓ ② Carottes A     |
| ▓▓▓▓▓▓▓▓▓▓▓▓ ③ 3,20 € / kg    |
| ▓ ① PHOTO ▓ ④ Ferme A.        |
| ▓▓▓▓▓▓▓▓▓▓▓▓                   |
| ▓▓▓▓▓▓▓▓▓▓▓▓         [Ajouter] |
+--------------------------------+
| ▓▓▓▓▓▓▓▓▓▓▓▓ ② Carottes B     |
| ▓▓▓▓▓▓▓▓▓▓▓▓ ③ 3,20 € / kg    |
| ▓ ① PHOTO ▓ ④ Ferme B         |
| ▓▓▓▓▓▓▓▓▓▓▓▓                   |
| ▓▓▓▓▓▓▓▓▓▓▓▓         [Ajouter] |
+--------------------------------+
| ▓▓▓▓▓▓▓▓▓▓▓▓ ② Carottes C     |
| ▓▓▓▓▓▓▓▓▓▓▓▓ ③ 3,20 € / kg    |
| ▓ ① PHOTO ▓ ④ Ferme C        |
| ▓▓▓▓▓▓▓▓▓▓▓▓                   |
| ▓▓▓▓▓▓▓▓▓▓▓▓         [Ajouter] |
+--------------------------------+ 360 px - BAS
```

- Ordre de lecture : ① photo, ② nom, ③ prix, ④ producteur.
- Leviers : taille et contraste (image colorée sur fond clair).
- Après « Ajouter » : le panier s'ouvre en panneau latéral.
- Raison : on reconnaît le produit à l'image, et environ trois produits restent visibles pour comparer.

## Croquis B — écarté
```
+--------------------------------+  360 px - HAUT
| Panier Local       [Panier (2)]|
| [ Rechercher un produit...    ]|
| [Catégorie v] [Dispo] [Bio]    |
+--------------------------------+
|                                |
|  ① FERME A                    |
|                                |
| [▓▓] ② Carottes     [Ajouter]  |
| [▓▓] ③ 3,20 € / kg             |
| [▓▓] ② Poireaux     [Ajouter]  |
| [▓▓] ③ 4,00 € / kg             |
+--------------------------------+
|                                |
|  ① FERME B                    |
|                                |
| [▓▓] ② Oeufs        [Ajouter]  |
+--------------------------------+ 360 px - BAS
```

- Ordre de lecture : ① producteur, ② nom, ③ prix.
- Leviers : taille (majuscules) et espace autour.
- Raison : la recherche porte sur le produit, pas sur le producteur.

## Prototype (EX-05)

- Question : Après avoir effectué une recherche sur un produit, un utilisateur peut-il l'ajouter à son panier en un clic et poursuivre ses recherches ?
- Réponse attendue : Oui = après « Ajouter », le panier s'ouvre en panneau latéral avec le produit ajouté ; quand je le ferme, je retrouve ma page de recherche.
- Ce que ce prototype ne prouve pas : La vitesse de la réponse serveur.