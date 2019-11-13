Dans la page "pivot administration", compléter les champs:
* **base uri** (l'url de base du serveur pivot) 
   > le / de fin est requis
   > Ce champs est rempli par défaut avec bon uri.
* **WS_KEY** qui est vote clé (privée) d'accès aux services Pivot
   > [Contacter l'équipe Pivot](http://pivot.tourismewallonie.be/index.php/2015-05-05-10-23-26/flux-de-donnees-3-1) pour en avoir une. (En mentionnant que c'est pour utiliser le plugin Wordpress)
* Sélectionner **votre maison de tourisme**
   > sera utilisé pour par exemple récupérer les communes liée à la maison de tourisme.
* Cocher "**include bootstrap**" afin que les templates par défaut fonctionnent

## Informations de test
Une DB Pivot de test existe, elle contient +ou- 30 offres de chaque type.

Voici les informations pour l'utiliser:
* **base uri** = [https://pivotwebstg.tourismewallonie.be/PivotWeb-CMS-3.1/](https://pivotwebstg.tourismewallonie.be/PivotWeb-CMS-3.1/)
* **WS_KEY** = 33aad9ce-bcef-47a2-ac6b-e146b8be90de

Quelques QUERY provenant de la DB PIVOT vous permettant de tester [page](Gérer-les-pages) & [shortcode](Les-shortcodes)
* Tous les types d'hébergement : QRY-01-0000-0001
* Des gîtes uniquement : QRY-01-0000-0002
* Découvertes et divertissement : QRY-01-0000-0003
* Itinéraires : QRY-01-0000-0004
* Restaurants : QRY-01-0000-0005

La documentation concernant la DB PIVOT se trouve [ici](http://pivot.tourismewallonie.be/index.php/2015-03-31-08-31-40/aide-pivot-web-3-1)
