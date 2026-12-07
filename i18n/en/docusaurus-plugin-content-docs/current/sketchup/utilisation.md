---
sidebar_position: 2
title: Usage
---

# Using the SketchUp extension

Browse an Archispec project's products from SketchUp, place their 3D models, paint with their materials, publish the project **3D scene**, and send a selection back as product 3D.

## Prerequisites

- Extension installed — see [Installation](/sketchup/installation)
- An Archispec project with products (ideally with a 3D model already generated or imported — see [3D models](/produits/generation-3d))

## Sign in and link a project

1. Open the **Archispec** panel (Extensions → Archispec → Open Panel)
2. Sign in with your archispec.fr credentials
3. Select the **project** to associate with the open `.skp` file

The project link is stored in the SketchUp model attributes. If you open another `.skp`, the panel resyncs automatically.

The panel has two tabs: **Products** and **3D**.

## Browse products

In the **Products** tab:

- Search by name
- Filter with the available options
- Open a product to see images, suppliers, and actions

**View on Archispec.fr** opens the product sheet in the browser.

## Place a 3D model

1. Choose a product with a **3D** badge (generated GLB, imported file, or linked from SketchUp)
2. Click **Place 3D in the model**
3. Click in the SketchUp model to position the component

:::tip
If the product has no 3D yet, generate or import it from the product sheet on the web, or use “Use selection as 3D” below.
:::

## Find a product already placed

When the product is already in the model, **Find in model** selects all instances tagged with that Archispec product id.

## Use selection as 3D

To attach a SketchUp component to a product sheet:

1. Select the component (or group) in the model
2. On the relevant product, click **Use selection as 3D**
3. Confirm

Archispec saves:

- a **`.skp`** file to reopen the component in SketchUp
- a **`.glb`** preview for the product sheet on the web

## Publish the project 3D scene

To publish the **entire model** to the project **3D** tab on Archispec:

1. Open the panel **3D** tab
2. (Optional) Enable **Share with client**
3. Click **Publish**

If a scene already exists, choose to **publish a new version** or **replace the current version**.

Full details: [Project 3D scene](/projet/scene-3d).

## Add a material

From a product:

1. Click **Add to materials**
2. Choose the product **image** as a texture, or a **flat color** (eyedropper)
3. With the Paint Bucket tool, click a face to apply the material

## Troubleshooting

### The panel does not open

- Check that the extension is enabled in Extension Manager
- Restart SketchUp
- Confirm you are on SketchUp **Desktop 2025+**

### “Select a project to continue”

The open `.skp` is not linked to a project yet. Choose a project in the panel dropdown.

### Cannot place 3D

- The product must have a 3D model (GLB or linked SKP)
- Check your connection and that you are a member of the project
- Signed download links expire: retry the action to refresh one

### Cannot publish the 3D scene

- Check that a project is selected in the panel
- SketchUp Desktop 2025+ is required for GLB export
- Try again after saving the model

### “SketchUp 2025 required”

Native GLB import needs SketchUp 2025 or newer. Update SketchUp, or use a linked `.skp` instead of a GLB.

### Update fails

Reinstall from [Extension Warehouse](https://extensions.sketchup.com/extension/0fc103b5-9268-4e83-8a90-99a8bfda4add/archispec), or via [archispec.fr/en/sketchup](https://archispec.fr/en/sketchup).
