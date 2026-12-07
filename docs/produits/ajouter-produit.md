---
sidebar_position: 4
title: Ajouter un produit
---

# Ajouter un produit

Ajoutez des produits à votre projet depuis différentes sources.

## Méthodes d'ajout

### Depuis le catalogue

Ajoutez des produits déjà présents dans le [catalogue](/catalogue) :

1. Ouvrez **Catalogue**
2. Cochez les produits à ajouter
3. Cliquez sur **Ajouter au projet**
4. Choisissez le projet, puis confirmez avec **Ajouter au projet**

Les produits sont copiés avec leurs informations (prix, images, descriptions, etc.).

### Créer un nouveau produit

Créez un produit directement dans le projet :

1. Dans l'onglet **Produits**, cliquez sur **+**, puis sur **Produit**
2. Le panneau **Nouveau produit** s'ouvre. Remplissez les informations

#### Onglet Détails

- **Nom** : Nom du produit (obligatoire)
- **Référence** : Référence interne ou du fabricant
- **Type de produit** : Catégorie(s) du produit — gérez la liste dans [Types de produits](/agence/types-produits)
- **Description** : Description détaillée
- **Note technique** : Notes internes (jamais visibles par les clients ; exportables dans le carnet et la feuille de calcul)
- **Fabricant** : Nom du fabricant
- **Fournisseur** : Nom du fournisseur
- **Zones** : une ou plusieurs pièces, étages ou autres divisions — voir [Plusieurs zones](#plusieurs-zones) et [Gestion des zones](/projet/gestion-sections)
- **Lot** : Corps de métier associé — voir [Gestion des lots](/projet/gestion-lots)

#### Fourniture / pose

Visible uniquement si un lot est sélectionné :

- **Fourniture & pose**
- **Pose seule**
- **Ni fourniture, ni pose**

- **Statut** : Étape du cycle de vie (voir [Statuts des produits](/produits/statuts-produits))
- **Suivi de livraison** (visible par le client lorsqu'ils sont renseignés) :
  - Date de réception estimée
  - Lien de suivi (URL du transporteur)
  - Numéro de suivi

Si un lien de suivi est présent, le bouton **Suivre le colis** ouvre le suivi dans un nouvel onglet.

#### Onglet Finances

- **Prix unitaire**
- **Unité**
- **TVA**
- **Marge**
- **Répartition par zone** : quantité et montant de chaque zone. La quantité totale est la somme de ces quantités.

3. Ajoutez des images si nécessaire :
   - Cliquez sur **Ajouter des images**
   - Sélectionnez les fichiers depuis votre ordinateur
   - Glissez-déposez les images ou cliquez pour parcourir

4. Cliquez sur **Créer**

### Depuis l'extension Chrome

L'extension Chrome permet d'ajouter rapidement des produits depuis n'importe quel site web :

1. Installez l'extension Chrome (voir [Installation de l'extension](/extension/installation))
2. Naviguez sur un site web contenant un produit
3. Cliquez sur l'icône de l'extension
4. L'extension extrait automatiquement les informations du produit
5. Vérifiez et complétez les informations si nécessaire
6. Sélectionnez le projet de destination
7. Cliquez sur **Ajouter au projet**

Consultez la [documentation de l'extension](/extension/utilisation) pour plus de détails.

## Consulter et modifier un produit

Cliquez sur un produit dans la liste pour ouvrir sa fiche dans un **panneau latéral** à droite. La liste reste visible derrière.

Le panneau propose plusieurs onglets :

| Onglet | Contenu |
|--------|---------|
| **Détails** | Informations produit, images, zones, lot, suivi |
| **Finances** | Prix, TVA, marge, répartition par zone |
| **Chat** | Discussion interne ou externe autour du produit |
| **3D** | Modèles 3D (génération ou import) |
| **Fichiers** | Documents attachés au produit |
| **Historique** | Qui a modifié le produit, et quand |

## Historique

L'onglet **Historique** indique qui a modifié le produit, et à quelle heure. Il est réservé à l'équipe du projet.

1. Ouvrez la fiche du produit
2. Cliquez sur **Historique**

Chaque entrée affiche la personne, l'heure et l'action :

- **a créé le produit**, ou **a importé le produit depuis l'extension**
- **a modifié** un ou plusieurs champs

Pour une modification, l'ancienne valeur apparaît barrée, puis la nouvelle. Les champs couvrent notamment le titre, le prix, la quantité, les **Emplacements** et le statut.

Les entrées sont regroupées sous **Aujourd'hui**, **Hier**, ou une date. Une action faite depuis le portail client porte la mention **Portail client**.

Activez **Actions client** pour ne garder que ces actions. **Voir plus** charge les entrées suivantes. Sans activité, l'onglet affiche **Aucun historique pour le moment**.

## Synchroniser les modifications entre copies

Lorsque vous enregistrez un produit dupliqué, un interrupteur **Appliquer les modifications aux produits liés** peut apparaître en bas du formulaire.

Activez-le pour répercuter vos changements sur toutes les copies liées à ce produit (provenant d'une duplication). Désactivez-le pour ne modifier que la fiche courante.

## Plusieurs zones

Un produit peut occuper plusieurs zones. Chaque zone a sa propre quantité.

1. Ouvrez la fiche du produit
2. Dans **Zones**, choisissez la zone et sa quantité
3. Cliquez sur **Ajouter une zone** pour un autre emplacement
4. **Quantité totale** affiche la somme

Retirez une zone avec la croix de sa ligne (**Retirer la zone**). Dans la liste regroupée par zone, le produit apparaît dans chacune de ses zones.

Pour ajouter la même zone à plusieurs produits d'un coup, utilisez **Ajouter une zone** dans [Modifier en lot](/produits/selection#modifier-en-lot).

## Dupliquer un produit

**Dupliquer** crée une nouvelle fiche, copie de la zone depuis laquelle vous ouvrez le produit, avec la quantité de cette zone.

1. Ouvrez la fiche du produit
2. Cliquez sur le menu **⋮**
3. Choisissez **Dupliquer**

La copie est créée en arrière-plan. Pour garder une seule fiche et la montrer dans plusieurs zones, ajoutez des zones au lieu de dupliquer.

## Conseils

- Utilisez le [catalogue](/catalogue) pour les produits récurrents
- Créez des produits dans le projet pour les produits spécifiques à un chantier
- Utilisez l'extension Chrome pour extraire rapidement des produits depuis des sites web
- Ajoutez toujours des images pour faciliter l'identification des produits
