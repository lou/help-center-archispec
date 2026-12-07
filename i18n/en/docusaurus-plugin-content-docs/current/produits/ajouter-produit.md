---
sidebar_position: 4
title: Add a product
---

# Add a product

Add products to your project from different sources.

## Adding methods

### From the catalogue

Add products already in the [catalogue](/catalogue):

1. Open **Catalogue**
2. Check the products to add
3. Click **Add to project**
4. Choose the project, then confirm with **Add to project**

Products are copied with their information (price, images, descriptions, etc.).

### Create a new product

Create a product directly in the project:

1. In the **Products** tab, click **+**, then **Product**
2. The **New product** panel opens. Fill in the information

#### Details tab

- **Name**: Product name (required)
- **Reference**: Internal or manufacturer reference
- **Product type**: Product category(ies) — manage the list in [Product types](/agence/types-produits)
- **Description**: Detailed description
- **Technical note**: Internal notes (never visible to clients; exportable in the booklet and spreadsheet)
- **Manufacturer**: Manufacturer name
- **Supplier**: Supplier name
- **Areas**: one or more rooms, floors, or other divisions — see [Several areas](#several-areas) and [Area management](/projet/gestion-sections)
- **Lot**: Associated trade — see [Lot management](/projet/gestion-lots)

#### Supply / install

Visible only when a lot is selected:

- **Supply & install**
- **Install only**
- **Neither supply nor install**

- **Status**: Lifecycle stage (see [Product statuses](/produits/statuts-produits))
- **Delivery tracking** (visible to the client when filled in):
  - Estimated receipt date
  - Tracking link (carrier URL)
  - Tracking number

If a tracking link is present, the **Track package** button opens tracking in a new tab.

#### Finances tab

- **Unit price**
- **Unit**
- **VAT**
- **Markup**
- **Breakdown by area**: quantity and amount of each area. The total quantity is the sum of these quantities.

3. Add images if needed:
   - Click **Add images**
   - Select files from your computer
   - Drag and drop images or click to browse

4. Click **Create**

### From the Chrome extension

The Chrome extension lets you quickly add products from any website:

1. Install the Chrome extension (see [Extension installation](/extension/installation))
2. Navigate to a website containing a product
3. Click the extension icon
4. The extension automatically extracts product information
5. Review and complete the information if needed
6. Select the destination project
7. Click **Add to project**

See the [extension documentation](/extension/utilisation) for more details.

## View and edit a product

Click a product in the list to open its sheet in a **side panel** on the right. The list remains visible behind it.

The panel offers several tabs:

| Tab | Content |
|-----|---------|
| **Details** | Product info, images, areas, lot, tracking |
| **Finances** | Price, VAT, markup, breakdown by area |
| **Chat** | Internal or external discussion around the product |
| **3D** | 3D models (generation or import) |
| **Files** | Documents attached to the product |
| **History** | Who changed the product, and when |

## History

The **History** tab shows who changed the product, and at what time. Project members see it.

1. Open the product sheet
2. Click **History**

Each entry shows the person, the time, and the action:

- **created the product**, or **imported the product from the extension**
- **changed** one or more fields

For a change, the previous value is struck through, then the new value. Fields include the title, the price, the quantity, the **Placements**, and the status.

Entries are grouped under **Today**, **Yesterday**, or a date. An action from the client portal is marked **Client portal**.

Turn on **Client only** to keep only those actions. **See more** loads the next entries. With no activity, the tab shows **No history yet**.

## Sync changes across copies

When you save a duplicated product, a **Apply changes to linked products** toggle may appear at the bottom of the form.

Enable it to propagate your changes to all copies linked to this product (from duplication). Disable it to edit only the current sheet.

## Several areas

A product can sit in several areas. Each area has its own quantity.

1. Open the product sheet
2. Under **Areas**, choose the area and its quantity
3. Click **Add area** for another placement
4. **Total quantity** shows the sum

Remove an area with the cross on its row (**Remove area**). In a list grouped by area, the product appears in each of its areas.

To add the same area to several products at once, use **Add area** in [Bulk edit](/produits/selection#bulk-edit).

## Duplicate a product

**Duplicate** creates a new sheet, a copy of the area from which you open the product, with that area's quantity.

1. Open the product sheet
2. Click the **⋮** menu
3. Choose **Duplicate**

The copy is created in the background. To keep a single sheet and show it in several areas, add areas instead of duplicating.

## Tips

- Use the [catalogue](/catalogue) for recurring products
- Create products in the project for site-specific items
- Use the Chrome extension to quickly extract products from websites
- Always add images to make products easy to identify
