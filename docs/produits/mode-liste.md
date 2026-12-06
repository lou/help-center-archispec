---
sidebar_position: 3
title: Mode liste
---

import { SlidersHorizontal } from "lucide-react";

# Mode liste

Sur la page **Produits**, le mode liste affiche chaque produit sur une ligne compacte. La grille affiche des cartes.

## Passer en liste

1. Ouvrez le projet, puis **Produits**
2. Dans la barre d’actions, à droite de **Filtres**, ouvrez le menu <SlidersHorizontal strokeWidth={1.5} size={16} style={{ marginBottom: -3 }} /> **Options d’affichage des produits**
3. Sous **Affichage**, choisissez **Liste**

:::tip
Le choix grille / liste est mémorisé pour vos prochaines visites.
:::

## Ce que montre une ligne

- la miniature et le titre : cliquez sur le titre pour ouvrir la fiche
- le statut : changez-le directement sur la ligne
- le prix, si le [mode prix](/produits/mode-prix) est activé

## Options du même menu

| Option | Effet |
|--------|--------|
| **Affichage** | **Grille** ou **Liste** |
| **Éléments affichés** | **Produits et prestations**, **Produits uniquement** ou **Prestations uniquement** |
| **Regrouper par** | **Zone** ou **Lot**, si le projet a des lots |
| **Taille des images** | Taille des cartes en mode grille |

Sur grand écran, **Éléments affichés** a aussi un raccourci dans la barre d’actions.

## Plusieurs zones

Un produit présent dans plusieurs zones apparaît une fois dans chaque zone, quand le regroupement est par zone, avec la quantité de cette zone.

## Articles liés

- [Mode prix](/produits/mode-prix)
- [Filtrer les produits](/produits/filtres)
- [Prestations](/produits/prestations)
