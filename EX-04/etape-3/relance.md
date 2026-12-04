# EX-04, la relance

Voici le fichier `panier-brut.html`. Corrige les points suivants et rends le fichier HTML complet.
Ne modifie rien d'autre : ni la mise en page, ni les textes existants, ni les données.

1. L'image `img` n'a pas d'attribut `alt` (WCAG 1.1.1) : ajoute un texte alternatif, ou `alt=""` si elle est décorative.
2. Les champs `#q0`, `#q1`, `#q2` n'ont pas de label (WCAG 1.3.1, 4.1.2) : donne à chacun un nom « Quantité » suivi du nom du produit.
3. Contraste insuffisant, 4,5:1 exigé (WCAG 1.4.3) : `.pu` #909090 sur #ffffff (3,19:1), `.aide` #8c8c8c sur #f7f7f7 (3,14:1), `.cont` #8d8d8d sur #ffffff (3,32:1). Fonce ces trois textes jusqu'à 4,5:1 au moins.
4. Les boutons `.q` (- et +) font 18 x 18 px, 24 x 24 px minimum (WCAG 2.5.8) : agrandis-les.
5. La page n'a pas de zone `main` : place le contenu dans un `<main>`.
6. Le titre passe de `h1` à `h3` : remplace le `h3` par un `h2` de même apparence.
7. « Appliquer » et « Valider la commande » sont des `div`, inatteignables au clavier (WCAG 2.1.1) : fais-en des `<button>`.
8. La touche Entrée dans le champ code promo ne fait rien : elle doit appliquer le code.
9. Les quantités acceptent les négatifs et le texte (NaN affiché) : n'accepte que des entiers à partir de 1, et affiche un message d'erreur sinon.
10. Un code promo inconnu ne produit aucun message : affiche une erreur.
11. « Valider la commande » ne montre rien : affiche un message de confirmation.
