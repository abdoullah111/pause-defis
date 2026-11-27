## Types de retour des méthodes (Jour 1)

* `filter` : retourne un tableau (`Array`) contenant les éléments qui vérifient la condition.
* `map` : retourne un nouveau tableau (`Array`) de même longueur avec les éléments transformés.
* `find` : retourne un seul élément (`object` ou autre selon le tableau) correspondant au premier match, ou `undefined`.
* `some` : retourne un booléen (`true` ou `false`) si au moins un élément vérifie la condition.
* `every` : retourne un booléen (`true` ou `false`) uniquement si tous les éléments vérifient la condition.

---

## Bilan rapide (3 lignes)

1. Ce que fait mon code : il interroge le tableau `articles` avec `filter`, `map`, `find`, `some` et `every`, puis affiche chaque résultat dans la console.
2. La ligne qui m'a bloqué : les lignes utilisant `some` et `every`, car je ne savais pas qu'elles retournaient un booléen (`true` ou `false`).
3. Ce que j'ai appris : la différence entre retourner un tableau (`filter`, `map`), un seul élément (`find`) ou un booléen (`some`, `every`).