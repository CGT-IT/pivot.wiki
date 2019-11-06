## Le shortcode "pivot_shortcode"
Pour ajouter une liste d'offres dans une page ou un post dans Wordpress.

Le minimum à déclarer pour que ça fonctionne
```php
[pivot_shortcode query='QRY-1B-0000-0001' type='hebergement']
```
Ensuite, il est possible d'ajouter d'autres paramètres

| Paramètres    | Valeur        | Requis |
| ------------- | ------------- | ------ |
| `query` = le même principe que pour les pages | une Query prédéfinie dans Pivot (même système que pour les pages) | &#10004; |
| `type` | une des valeurs disponible dans "Parent Category" là où sont gérer les types d'offres | &#10004; |
| `nboffers` =  le nombre d'offres à afficher | un chiffre, si pas spécifié c'est **3** par défaut | &#10008; |
| `filterurn` | **URN** (champ) sur lequel il faut filtrer | &#10008; |
| `operator` = opérateur de comparaison du champs | _equal_, _notequal_, _like_, _notlike_, _lesser_, _lesserequal_, _greater_, _greaterequal_ | &#10008; // &#10004; [en fonction du `type` de l'**URN**](Gérer-les-filtres#liste-des-type-durn-possible-ou-non) |
| `filtervalue` = la valeur recherchée | un chiffre / un mot | &#10008; // &#10004; [en fonction du `type` de l'**URN**](Gérer-les-filtres#liste-des-type-durn-possible-ou-non) |
| `sortmode` = triage | _shuffle_, _ASC_, _DESC_ | &#10008; |
| `sortfield` | **URN** (champ) sur lequel il faut trier  | &#10008; // &#10004; [en fonction de `sortmode`]|

### Exemples concrets:

Affiche **8** offres d'hébergement **aléatoirement** et filtré sur le faite que ce soit des **Gîtes**
```php
[pivot_shortcode query='QRY-1B-0000-0001' type='hebergement' nboffers='8' filterurn ='urn:typ:2' sortmode='shuffle']
```

Affiche **6** offres d'hébergement trié par **ordre croissant** sur le **nom** et filtré sur une **capacité de base** **> ou =** à **8**
```php
[pivot_shortcode query='QRY-1B-0000-0001' type='hebergement' nboffers='8' filterurn ='urn:fld:capbase' operator='greaterequal' filtervalue='8' sortmode='ASC' sortfield='urn:fld:nomofr']
```

En cas d'erreur d'écriture du shortcode, un message d'avertissement apparaîtra en passant sur la vue du post ou de la page.

**Et sinon un "constructeur" de shortcode est disponible en bas des pages d'éditions des pages / posts**

## Le shortcode "pivot_shortcode_offer_details"
Pour afficher les détails d'une offre spécifique dans une page ou un post dans Wordpress.

Ce qu'il faut déclarer pour que ça fonctionne
```php
[pivot_shortcode_offer_details offerid='XXX_XXXX_XXXXXXXX']
```
Le paramètre **offerid** étant l'ID PIVOT de l'offre.

