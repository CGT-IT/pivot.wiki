Il faut tout d'abord savoir que c'est basé sur une **Query** venant de Pivot.
Il faut donc avoir une première réflexion de savoir comment on veut organiser son site.

Pour les hébergements par exemple:
* est-ce que je fais une page par `type` ?
    > Dans ce cas, je dois prévoir une **Query** par type
* est-ce que je fais avec tous les hébergements et je laisse au visiteur la possibilité de filtrer sur les types ?
    > Dans ce cas, une **Query** suffira et c'est via l'ajout de filtre qu'il faudra jouer

Dans "Manage pages", il est possible d'`ajouter`, `modifier` ou `supprimer` une page

## Ajouter une page

* **Query** = une Query qui est prédéfinie dans Pivot et lié à la WS_KEY
    > C'est donc lié à la clé privée
    > (un exemple de query: QRY-1B-0000-0001)
* **Type** = définir le type de la Query
    > permet de dire au système la catégorie de type d'offres qui se trouve dans la Query
* **Montrer la carte** = définir si on montre la carte par défaut ou non
* **Path** = l'url d'accès à la page 
    > (par exemple `campings` si on veut une page qui n'affiche que les campings)
On se retrouvera donc avec une page campings accessible à l'url www.ma-maison-de-tourisme.be/campings
* **Title** = Le titre de la page qui sera visible pour tous
* **Sort mode** pour choisir le mode de triage 
  * _ascending_ = A -> Z
  * _descending_ = Z -> A
  * _shuffle_ = aléatoire
  > si ascending  ou descending , il faut fournir l'identifiant du champ sur lequel on trie (**URN** ex: urn:fld:nomofr)

**BUG connu**: Si après création d'une page, vous trouvez les pages de détails d'une offre en **404, juste éditer et sauver cette même page sans rien changer** (c'est un problème de cache qu'on arrive pas à résoudre)