---
sidebar_position: 3.5
title: Mode prix
---

import { Euro } from "lucide-react";

# Mode prix

Le mode prix affiche les montants sur la page **Produits**. Il est indépendant de la [grille ou de la liste](/produits/mode-liste).

## Activer le mode prix

Dans la barre d’actions, cliquez sur <Euro strokeWidth={1.5} size={16} style={{ marginBottom: -3 }} /> **Afficher les prix**.

Sur petit écran, le même interrupteur se trouve dans le menu **Options d’affichage des produits**.

Quand le mode prix est activé :

- chaque carte ou chaque ligne montre le prix
- le total de la sélection, des filtres ou du projet apparaît dans la barre d’actions
- le total de chaque **zone** ou **lot** s’affiche à droite du nom du groupe

Le format HT ou TTC suit les [paramètres d’affichage des prix](/projet/parametres-prix) du projet.

## Modifier un prix

En mode **Liste**, cliquez sur le prix d’une ligne (**Modifier le prix**).

Le détail propose **Prix HT**, la devise, la quantité, l’unité, la majoration et la **TVA**. Le montant est enregistré quand vous quittez le champ. Le **Total** de la ligne se met à jour dans le détail.

## Découpage des totaux

Cliquez sur le total dans la barre d’actions. Le découpage distingue, lorsqu’ils s’appliquent :

- **Sélection**
- **Filtres**
- **Total du projet**

Pour chaque niveau : **Marge**, **Hors taxe** et **TTC**. La part des prestations apparaît en **dont prestations** quand elle existe.

## Côté client

Sur le [portail client](/portail-client/vue-ensemble), l’affichage reste en grille. Si le partage des prix est activé, le client active **Afficher les prix** dans **Options d’affichage des produits** pour voir les montants sur les cartes et le total dans la barre d’actions.

## Articles liés

- [Mode liste](/produits/mode-liste)
- [Paramètres des prix](/projet/parametres-prix)
- [Budget](/projet/budget)
- [Prestations](/produits/prestations)
