Ajouter des filtres à une page pour permettre au visiteur de faire une recherche.

Par exemple sur les services et/ou les équipements proposé par un hébergement.

Pour ajouter un filtre, ça se fait au niveau de la gestion des pages via le bouton **Add filter**.

L'ajout est assez simple, il suffit de fournir l'identifiant du champ (**URN**) sur lequel on veut pouvoir filtrer et de cliquer sur le bouton `Load URN Infos`. Ces **URN** on les trouvent dans [la documentation de Pivot](http://pivot.tourismewallonie.be/index.php/9-pivot-gest-pc/142-types-de-fiches-pivot). Chaque fiche ayant des URN communs ou d'autres bien spécifiques. 

D'où entre autre le faite de rassembler ces fiches dans une même catégorie.
 > Ex: _Gîte_ et _Chambre d'hôtes_ sous **hebergement**

Ensuite le titre du filtre est chargé avec sa valeur par défaut (Label du champ dans Pivot) avec la possibilité de le modifier.
Le champ suivant est `Operator` qui est l'opérateur de comparaison

En fonction du `type` de l'**URN**, ce champ `Operator` aura un comportement différent:
1. soit il n'est pas possible de les ajouter en tant que filtre;
   ```
   Il y aura un message d'erreur.
   ``` 
1. soit l'opérateur est déduit par défaut;
   ```
   Le champ operator sera grisé et non modifiable
   ```
1. soit c'est à l'utilisateur de décider de l'opérateur de comparaison.


### Liste des `type` d'**URN** possible ou non:

| Cas 1 (refus) | Cas 2 (déduction) | Cas 3 (choix par l'utilisateur) |
| ----------- | -------------------------------- | ------------------- |
| Choice | Boolean | Il faut choisir un des opérateurs de comparaison: _equal_, _notequal_, _like_, _notlike_, _lesser_, _lesserequal_, _greater_, _greaterequal_ |
| MultiChoice | Type |  |
| Object | Value |  |
| Panel |  |  |
| Type de champ |  |  |
| HMultiChoice |  |  |



***


### Exemples de filtre






