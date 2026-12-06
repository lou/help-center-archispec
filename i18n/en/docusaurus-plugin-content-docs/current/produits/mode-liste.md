---
sidebar_position: 3
title: List mode and price display
---

import { SlidersHorizontal } from "lucide-react";

# List mode and price display

On the **Products** page, the action bar controls layout, which items are shown, and whether prices are visible.

## View options

In the action bar, to the right of **Filters**, open the <SlidersHorizontal strokeWidth={1.5} size={16} style={{ marginBottom: -3 }} /> **Product display options** menu:

| Option | Effect |
|--------|--------|
| **Layout** | **Grid** (cards) or **List** (compact rows) |
| **Displayed items** | **Products and services**, **Products only**, or **Services only** |
| **Group by** | **Area** or **Lot** |
| **Image size** | Card size in grid mode |

On larger screens, **Displayed items** and **Show prices** also appear as direct shortcuts in the action bar.

:::tip
Your grid / list choice is remembered for later visits.
:::

## Show prices

The **Show prices** button (euro icon) turns amounts on or off on the **Products** page. It is **independent** of grid or list layout.

When it is on:

- each card (grid) or row (list) shows the price
- the project **total** (or the selection / active filters total) appears in the action bar
- each **area** or **lot** total appears to the right of the group name

Excl. tax / incl. tax format follows the project [price display settings](/projet/parametres-prix).

### Edit a price from the list

In **List** mode, with prices shown, click a row's price to open the breakdown (unit price, quantity, markup, taxes) and save without leaving the list. You can also edit the title and status inline on the row.

### Totals breakdown

Click the total in the action bar to open the amount breakdown for:

- current selection
- applied filters
- overall project

For each level: markup, excl. tax, and incl. tax. The services share appears as **including services** when present.

## Multiple areas

A product placed in several areas appears once in each area (when grouped by area), with that area's quantity.

## On the client side

In the [client portal](/portail-client/vue-ensemble), the layout stays as a grid. If price sharing is enabled, the client turns on **Show prices** in the view menu to see amounts on cards and the total in the action bar.

## Related articles

- [Price settings](/projet/parametres-prix)
- [Filter products](/produits/filtres)
- [Budget](/projet/budget)
- [Services](/produits/prestations)
