à partir d'une page, il est possible d'y ajouter des filtres.

En fonction du `type` de l'**URN**, il y aura un comportement différent:
* soit il n'est pas possible de les ajouter en tant que filtre
    - [ ] Choice
    - [ ] MultiChoice
    - [ ] Object
    - [ ] Panel
    - [ ] Type de champ
    - [ ] HMultiChoice
* soit l'opérateur est déduis par défaut.
    - [x] Boolean
    - [x] Type
    - [x] Value
* soit c'est à l'utilisateur de décider du comparateur

| Non accepté | Opérateur automatiquement choisi | Opérateur à choisir |
| ----------- | -------------------------------- | ------------------- |
| Choice | Boolean |  |
| MultiChoice | Type |  |
| Object | Value |  |
| Panel |  |  |
| Type de champ |  |  |
| HMultiChoice |  |  |

Liste des `type` d'**URN** possible ou non:

