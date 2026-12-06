---
sidebar_position: 3
title: Mode liste et affichage des prix
---

import { SlidersHorizontal } from "lucide-react";

# Mode liste et affichage des prix

Sur la page **Produits**, la barre d’actions contrôle la mise en page, les éléments visibles et l’affichage des prix.

## Options d’affichage

Dans la barre d’actions, à droite de **Filtres**, ouvrez le menu <SlidersHorizontal strokeWidth={1.5} size={16} style={{ marginBottom: -3 }} /> **Options d’affichage des produits** :

| Option | Effet |
|--------|--------|
| **Affichage** | **Grille** (cartes) ou **Liste** (lignes compactes) |
| **Éléments affichés** | **Produits et prestations**, **Produits uniquement** ou **Prestations uniquement** |
| **Regrouper par** | **Zone** ou **Lot** |
| **Taille des images** | Taille des cartes en mode grille |

Sur grand écran, **Éléments affichés** et **Afficher les prix** ont aussi des raccourcis directs dans la barre d’actions.

:::tip
Le choix grille / liste est mémorisé pour vos prochaines visites.
:::

## Afficher les prix

Le bouton **Afficher les prix** (icône euro) active ou masque les montants sur la page **Produits**. Il est **indépendant** de la vue grille ou liste.

Quand il est activé :

- chaque carte (grille) ou ligne (liste) montre le prix
- le **total** du projet (ou de la sélection / des filtres actifs) apparaît dans la barre d’actions
- le total de chaque **zone** ou **lot** s’affiche à droite du nom du groupe

Le format HT ou TTC suit les [paramètres d’affichage des prix](/projet/parametres-prix) du projet.

### Modifier un prix depuis la liste

En mode **Liste**, avec les prix affichés, cliquez sur le prix d’une ligne pour ouvrir le détail (prix unitaire, quantité, marge, taxes) et enregistrer sans quitter la liste. Vous pouvez aussi modifier le titre et le statut directement sur la ligne.

### Découpage des totaux

Cliquez sur le total dans la barre d’actions pour ouvrir le découpage des montants :

- sélection en cours
- filtres appliqués
- projet global

Pour chaque niveau : marge, HT et TTC. La part des prestations apparaît en **dont prestations** quand elle existe.

## Plusieurs zones

Un produit présent dans plusieurs zones apparaît une fois dans chaque zone (en regroupement par zone), avec la quantité de cette zone.

## Côté client

Sur le [portail client](/portail-client/vue-ensemble), l’affichage reste en grille. Si le partage des prix est activé, le client active **Afficher les prix** dans le menu d’affichage pour voir les montants sur les cartes et le total dans la barre d’actions.

## Articles liés

- [Paramètres des prix](/projet/parametres-prix)
- [Filtrer les produits](/produits/filtres)
- [Budget](/projet/budget)
- [Prestations](/produits/prestations)
