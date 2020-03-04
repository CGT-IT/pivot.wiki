### Attention cette partie est plus destiné au profil développeur

Il faudra toucher à du code HTML & PHP pour modifier l'existant.

Les types d'offres sont rassemblées dans des catégories ([par défaut](Gérer-les-types-d'offres): `herbegement` / `activite` / `default` /...). Ces offres sont censées avoir un maximum de champs en commun.

**3 templates** sont à créer ou à customiser par catégorie (le listing + vignette et le détail)
Il ne faut pas modifier l'original. Si vous souhaitez modifier le(s) template(s) par défaut, 

**\> Cloner l(es)'existant(s) à la racine de votre thème**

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
Following lines should be included in ***.list-template.php**

```php
// To know on which page you are
<?php $pivot_page = pivot_get_page_path(_get_path()); ?>
// Should be mandatory, will override "404" title with real title (coming from 'manage page')
<title><?php print $_SESSION['pivot'][$pivot_page->id]['page_title'] .' - '. get_bloginfo('name');?></title>

// Include default header
<?php get_header(); ?>
// Include sidebar or other ...
<?php get_sidebar(); ?>

// If you want to include filters directly in the template (must be include in the beginning)
<?php pivot_add_filters(); ?>

// Get offers
<?php $offres = pivot_lodging_page($pivot_page->id); ?>
// Loop on offers
<?php foreach($offres as $offre): ?>
  // Construct file name for the template "details part"
  <?php $name = 'pivot-'.$pivot_page->type.'-details-part-template'; ?>
  // Add Path and map to $offre object
  <?php $offre->path = $_SESSION['pivot'][$pivot_page->id]['path']; ?>
  <?php $offre->map = $_SESSION['pivot'][$pivot_page->id]['map']; ?>
  // Print "vignette" of the offer detail
  <?php print pivot_template($name, $offre); ?>
<?php endforeach; ?>

// Add pagination
<?php echo _add_pagination($_SESSION['pivot'][$pivot_page->id]['nb_offres']); ?>
```

$offre is an object with all details. You'll have to var_dump it to see what it contains. It depends of each type of offers.

Following lines should be included in ***.details-part-template.php**

```php
// To get $offre object
<?php $offre = $args; ?>
```
Following lines should be included in ***.details-template.php**

```php
<?php global $offre_meta_data; ?>
<!--if offer comes from url or by arguments-->
<?php if(isset($args->estActive)): ?>
  <?php $offre = $args; ?>
<?php else: ?>
  <?php $offre = _get_offer_details(); ?>
  <?php _check_is_offer_active($offre); ?>
  <?php _add_meta_data($offre, 'details'); ?>
  <?php get_header(); ?>
<?php endif;?>
```
And ending with
```php
<?php if(!isset($args->estActive)): ?>
  <?php get_footer(); ?>
<?php endif;?>
```
**Just browse default template to see how it's build.**

There are some usefull functions to help to build the template:
* _search_specific_urn_img($offre, $urn, $height, $color, $original = FALSE);
* _get_urn_value($offre, $urn);
* _get_ranking_picto($offre);
* _get_urn_documentation($urn);
* _get_urn_documentation_full_spec($urn);
* All functions in inc\pivot-template-helper.php

