Les types d'offres sont rassemblées dans des catégories (par défaut: `herbegement` / `activite` / `default` /...). [Ces offres sont censées avoir un maximum de champs en commun.](Gérer-les-types-d'offres)

**3 templates** sont à créer ou à customiser par catégorie (le listing + vignette et le détail)
Il ne faut pas modifier l'original. Si vous souhaitez modifier le(s) template(s) par défaut, 

\> Cloner l(es)'existant(s) à la racine de votre thème

Il en faut 3 par catégorie structurés de la façon suivante:
1. pivot-**nomdelacategorie**-list-template.php
    ```
    Va servir à afficher sous forme de liste les résultats d'une QUERY.
    ```
2. pivot-**nomdelacategorie**-details-template.php
    ```
    Va servir à afficher la page de détails d'une offre spécifique.
    ```
3. pivot-**nomdelacategorie**-details-part-template.php
    ```
    Il représente la vignette d'une offre.
    Ce template est inclus dans le template n°1 et sera également appelé dans les shortcodes
    ```