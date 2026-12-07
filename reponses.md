# Réponses – Exercice 1 : Préparer le projet

## a) À quoi sert un test automatisé ? Que vérifie le test « mentions » ?
- **Utilité d'un test automatisé :** Il vérifie automatiquement que le code produit le résultat attendu pour des entrées données, de manière reproductible et rapide. Il permet de détecter immédiatement les régressions lorsqu'on modifie le code ou qu'on intègre de nouvelles fonctionnalités (notamment dans un pipeline CI).
- **Ce que vérifie le test « mentions » :** Il teste la fonction `mention(moy)` sur trois cas représentatifs :
  1. `16.5` -> `"Très bien"` (moyenne supérieure ou égale à 16),
  2. `12` -> `"Assez bien"` (moyenne comprise entre 12 inclus et 14 exclus),
  3. `9.99` -> `"Non validé"` (moyenne strictement inférieure à 10).

## b) Pourquoi le dossier `dist/` est-il dans le `.gitignore` ?
Le dossier `dist/` contient des fichiers générés automatiquement à partir des fichiers sources (`index.html` et `src/notes.js`). L'ignorer évite d'encombrer l'historique Git avec des fichiers de build régénérables et limite les conflits de fusion lors du travail en binôme. En CI/CD, le workflow génère `dist/` à la volée pendant l'étape de build avant de le déployer (par exemple sur GitHub Pages).

## c) Que fait la commande `npm run build` ?
Elle exécute le script `"build": "node scripts/build.js"` défini dans `package.json`. Concrètement, `scripts/build.js` :
1. Supprime l'ancien dossier `dist/` s'il existe (`fs.rmSync("dist", { recursive: true, force: true })`),
2. Recrée l'arborescence `dist/src` (`fs.mkdirSync("dist/src", { recursive: true })`),
3. Copie `index.html` vers `dist/index.html` et `src/notes.js` vers `dist/src/notes.js`,
4. Affiche `"Build terminé : dossier dist/ prêt"`.