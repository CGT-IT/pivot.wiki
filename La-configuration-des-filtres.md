à partir d'une page, il est possible d'y ajouter des filtres.

En fonction du `type` de l'**URN**, il y aura un comportement différent:
1. soit il n'est pas possible de les ajouter en tant que filtre
1. soit l'opérateur est déduis par défaut.
1. soit c'est à l'utilisateur de décider de l'opérateur de comparaison (si pas dans les 2 autres cas)

Liste des `type` d'**URN** possible ou non:

| Cas 1 | Cas 2 | Cas 3 |
| ----------- | -------------------------------- | ------------------- |
| Choice | Boolean | Il faut choisir un des opérateurs de comparaison: _equal_, _notequal_, _like_, _notlike_, _lesser_, _lesserequal_, _greater_, _greaterequal_ |
| MultiChoice | Type |  |
| Object | Value |  |
| Panel |  |  |
| Type de champ |  |  |
| HMultiChoice |  |  |


