---
sidebar_position: 3.5
title: Price mode
---

import { Euro } from "lucide-react";

# Price mode

Price mode shows amounts on the **Products** page. It is independent of [grid or list](/produits/mode-liste).

## Turn on price mode

In the action bar, click <Euro strokeWidth={1.5} size={16} style={{ marginBottom: -3 }} /> **Show prices**.

On a small screen, the same switch is in the **Product view options** menu.

When price mode is on:

- each card or row shows the price
- the selection, filters, or project total appears in the action bar
- each **area** or **lot** total appears to the right of the group name

Excl. tax / incl. tax format follows the project [price display settings](/projet/parametres-prix).

## Edit a price

In **List** mode, click a row's price (**Edit price**).

The detail shows the price, the currency, the quantity, the unit, the markup, and the tax. The amount is saved when you leave the field. The line **Total** updates in the detail.

## Totals breakdown

Click the total in the action bar. The breakdown separates, when they apply:

- **Selection**
- **Filters**
- **Project total**

For each level: markup, excl. tax, and incl. tax. The services share appears as **including services** when present.

## On the client side

In the [client portal](/portail-client/vue-ensemble), the layout stays as a grid. If price sharing is enabled, the client turns on **Show prices** in **Product view options** to see amounts on the cards and the total in the action bar.

## Related articles

- [List mode](/produits/mode-liste)
- [Price settings](/projet/parametres-prix)
- [Budget](/projet/budget)
- [Services](/produits/prestations)
