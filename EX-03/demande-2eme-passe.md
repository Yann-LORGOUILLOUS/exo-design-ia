## Bloc 1 — Surface produit

- Écran : recherche de produits Panier Local (champ de recherche, filtre, liste, panier dans l'en-tête).
- Chaque produit montre : nom, producteur, prix avec son unité. Aucune photo, aucune image, aucun emplacement d'image.
- La recherche porte sur le nom ou la catégorie du produit.
- Un seul filtre, par catégorie : Tout, épicerie, crèmerie et œufs, fruits et légumes, fromages. Aucune autre catégorie.
- Ajouter un produit ouvre le panier dans un panneau latéral qui se met à jour. Il liste les produits ajoutés, sans total.

## Bloc 2 — Contexte d'usage

- Public : habitués qui vont vite et nouveaux venus qui découvrent.
- Mobile-first (360 px), desktop ensuite.
- Sur mobile, le filtre est au-dessus de la liste, toujours visible.
- Un état par écran, jamais deux à la fois : liste, chargement, erreur, aucun résultat, panier ouvert. Génère un écran séparé pour chacun.
- Cas limite : un nom de produit très long reste entier.

## Bloc 3 — Contraintes et goût

- Contraste AA, cibles tactiles d'au moins 44 px.
- Style « marché », chaleureux, obtenu uniquement avec la charte.
- À exclure : paiement, tri, comptes, newsletter, label bio.
- Sur une carte produit, le nom est vu en premier, puis le prix, puis le producteur.

## Données (les seules à afficher, recopiées telles quelles)

```csv
produit;producteur;categorie;prix;unite;dispo_du;dispo_au
Miel de châtaignier;Rucher des Causses;épicerie;9,50;pot de 250 g;2026-09-15;2026-12-20
Pain d'épices au miel de châtaignier;Rucher des Causses;épicerie;6,80;sachet de 350 g;2026-11-02;2026-12-20
Confiture extra de châtaigne et vanille Bourbon de Madagascar, pot familial à partager;Rucher des Causses;épicerie;11,40;pot de 320 g;2026-10-01;2026-12-20
Œufs plein air, douzaine;Ferme du Haut Bois;crèmerie et œufs;4,20;la douzaine;2026-01-05;2026-12-31
Œufs plein air, douzaine;Earl du Val Ferrand;crèmerie et œufs;4,60;la douzaine;2026-01-05;2026-12-31
Pommes de terre Amandine;Earl du Val Ferrand;fruits et légumes;3,10;le sac de 5 kg;2026-08-20;2027-03-15
Tomme de brebis, demi-affinée;Bergerie de la Combe Verte;fromages;14,90;la pièce d'environ 1,8 kg;2026-06-01;2027-02-28
Yaourts de brebis nature;Bergerie de la Combe Verte;crèmerie et œufs;3,40;barquette de 8 pots;2026-01-05;2026-12-31
Jus de pomme pétillant;Ferme du Haut Bois;;7,20;bouteille de 75 cl;2026-09-01;2027-01-31
```

Une catégorie vide reste vide : ce produit n'apparaît que sous « Tout ».
Les dates servent à savoir ce qui est en vente, elles ne s'affichent pas.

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

Aucune autre couleur : ni #E9ECEF ni #CED4DA. Surfaces en #F5F5F5, bordures en #212529, #FFFFFF réservé au texte des boutons.
N'ajoute aucun texte ni aucune mention non demandés (« Disponible aujourd'hui », « Indisponible », « Bio »).

Génère l'écran décrit par ces blocs. Applique la charte à la lettre : couleurs, tailles, espacements, composants autorisés, rien d'autre.
