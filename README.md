# boutique-react

Une mini-boutique en React et TypeScript : catalogue, recherche, filtre et panier.

## Lancer le projet

npm install
npm run dev

## Comparaison des deux ateliers

1. Appels à afficherPanier() et afficherCatalogue() : Atelier 1 : ... appels à afficherPanier() et ... à afficherCatalogue().
Atelier 2 : aucun, React met l'écran à jour quand l'état change.
Dans l'atelier 1, j'appelais afficherPanier() 3 fois et afficherCatalogue() 1 fois. Dans l'atelier 2, aucune fois : React met l'écran à jour quand l'état change.

2. Fichiers identiques, et pourquoi : types.ts, catalogue.ts, outils.ts et panier.ts sont identiques, car ils contiennent seulement des données et des calculs, sans toucher à la page.

3. Un avantage de React : Un avantage : avec React, l'écran se met à jour tout seul. Quand j'ajoute un produit, le compteur et le total changent sans appeler une fonction d'affichage.

Une difficulté : passer les props d'un composant à l'autre. Quand j'en oubliais une ou que la syntaxe était mal écrite, des erreurs rouges apparaissaient.
