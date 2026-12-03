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

# DESIGN.md - Panier Local, écran recherche, résultats, panier

## 1. Couleurs

- Fond : `#F5F5F5`
- Texte : `#212529`
- Action (boutons, liens) : `#2F6B3A`, texte du bouton `#FFFFFF`
- Erreur : `#B02A37`, toujours avec un message écrit

## 2. Espacements

- 4, 8, 16, 24 px uniquement
- Boutons et champs : 44 px de haut minimum

## 3. Typographie

- Police : `Roboto, Arial, sans-serif`
- Titre : 20 px, gras
- Texte : 16 px
- Aide : 14 px

## 4. Composants autorisés

- Champ de recherche
- Filtres
- Liste de produits
- Panier (accès dans l'en-tête, panneau latéral)
- Message d'état

## 5. Interdits

- Notes, étoiles, avis
- Promotions
- Stock ou « épuisé »
- Compte, connexion
- Paiement, livraison
- Tri, newsletter
- Action accessible uniquement au survol

Génère l'écran décrit par ces blocs. Applique la charte à la lettre : couleurs, tailles, espacements, composants autorisés, rien d'autre.
