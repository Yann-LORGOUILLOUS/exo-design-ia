# EX-05 - Relevé

## Ce que la navigation a révélé

- Les liens entre écrans étaient cassés après le téléchargement. J'ai renommé les dossiers et les fichiers.
- Quand je ferme le panier depuis « Aucun résultat », le champ affiche « fraises » mais la liste n'est pas filtrée.
- Au clavier, ce même panier ne se ferme pas avec `Échap` et le focus passe derrière. Depuis la recherche, tout fonctionne.

## Ouverture en local

Trois pages HTML, sans `package.json` : rien à installer ni à lancer, j'ouvre le fichier directement. Sans internet, la mise en forme, la police et les icônes manquent.

## Arborescence annotée

```
proto/
├── stitch_fichier_automator.zip      à garder : export d'origine
├── recherche-produits/
│   └── RechercheProduits.html        à garder : écran principal
├── recherche-aucun-resultat/
│   └── RechercheAucunResultat.html   à renommer : EtatAucunResultat.html, c'est un état de la recherche
└── recherche-panier-ouvert/
    └── RecherchePanierOuvert.html    à retirer : le panier existe déjà dans la recherche
```

## Conclusions

- **Quels composants ?** Aucun fichier de composant : l'en-tête, la recherche et la carte produit sont recopiés, et il y a deux panneaux panier différents (`RechercheProduits.html`, ligne 340 ; `RecherchePanierOuvert.html`, ligne 131).
- **D'où viennent les données ?** Les produits et les prix sont écrits en dur dans la page (`RechercheProduits.html`, à partir de la ligne 144), sans serveur. Seuls le panier et la recherche sont gardés dans le navigateur.
- **Où sont les états ?** « Panier vide » et « aucun résultat » sont dans le code. Le chargement et l'erreur sont absents.
