---
sidebar_position: 8
title: Planning
---

# Planning

**Planning** shows your [services](/produits/prestations) on a Gantt-style calendar: dates, durations, dependencies, lots, and validation deadlines. You run the job at the same place as your products.

:::tip
For a team to-do list (assignees, checklist, comments), use [Tasks](/projet/taches) instead — it’s not the same tool as Planning.
:::

## Access planning

1. Open your project
2. Click the **Planning** tab

:::info
Planning is enabled **per project**. When creating the project, or in **Settings** → **Edit**, turn on the **Planning** option. If the tab doesn't appear, check that planning is enabled for this project.
:::

## Enable planning on a project

1. Open the project **Settings**
2. Click **Edit**
3. Turn on the **Planning** option
4. Save

Turning planning off hides the tab and also disables client planning sharing.

To share the calendar with the client, then enable **Client space** sharing in the **Planning** tab, and mark services as visible. See [Share planning with the client](#share-planning-with-the-client).

## Add services to the planning

Two ways to fill the timeline:

### From planning

1. In the **Planning** tab, click **Create a service**
2. Enter the **title** (or a lot), **dates**, **duration**, **phase**, and **dependencies** if needed
3. Confirm

### From an existing service

1. Open a [service](/produits/prestations) (from the **Products** list, **Budget**, or planning)
2. Turn on **Visible on planning**
3. In the **Planning** tab of the sheet, click **Add a period**
4. Set the start date, duration, and optionally a **period name** (e.g. “Ground floor”)

The same service can have several periods on the timeline.

## Phases

**Phases** group services from the same project stage (Studies, Consultation, Construction, Handover, or custom labels).

### Create a phase

1. In the **Planning** tab, open the sidebar or a service form
2. Click **Create a phase**
3. Enter the **name** and choose a **color**
4. Confirm

Phases appear as colored bands above their associated services. You can collapse or expand each phase to simplify the view.

### Edit or delete a phase

1. Open the phase from the form or sidebar
2. Change the name or color, or delete the phase

Deleting a phase does not delete services — they are simply no longer grouped.

## Read the planning

Each row is a service (or one of its periods), with:

- Its period (start date → end date)
- Its optional **lot** (items in the same lot can be collapsed / expanded)
- Its optional phase
- Its dependencies (arrows between services)

You can switch between:

- **Day view** for fine-grained control
- **Week view** for day-to-day tracking
- **Month view** for a broader picture

Hide or show the **services list** on the left to free space on the timeline.

## Filter the planning

Use **Filters** to show only part of the calendar:

- **Lots** — one or more lots (including no lot)
- **Companies** — contractors derived from lots present on the planning

If nothing matches, **reset the filters** to show the planning again.

## Navigate quickly

- Click a **service name** to jump to its start date
- Click a **phase** label to jump to the start of that phase
- On load, the planning centers around today’s date

## Reorder services

In the side list, drag a service vertically to change its display order.

## Edit a service

1. Click a service **block** or a list entry to open the edit panel
2. Change the fields you need:
   - Title
   - Start date and duration (or periods)
   - Phase
   - Dependencies
   - Client visibility / visibility on planning

You can also open a [lot](/projet/gestion-lots) from planning to adjust its contractor or envelope.

## Manage dependencies

A service can depend on **several** earlier services:

1. In the edit panel, under **Linked to**, select the services that come before this one
2. Arrows appear between services to show the relationships
3. Click a linked service title to find it quickly on the timeline

If you move a parent service, dependent services follow automatically.

You can also create a link directly from the timeline with the link handle.

## Share planning with the client

1. In the **Planning** tab, open the **Share** menu
2. Enable **Client space** sharing
3. The client sees the **Planning** tab with services marked as visible

You can also control visibility **service by service** in the edit panel (**Shared with the client** / **Hidden from the client**).

## External links (read-only)

To share planning with someone outside Archispec (no account):

1. Open **Share** → **Manage links** (or **Shares**)
2. Click **New share**
3. Give it a name, set a **password**, and choose:
   - **Share the whole planning**, or
   - **Services to share** (by phase, with optional automatic inclusion of new services)
4. Send the **link** and the **password**

The recipient views planning read-only after entering the password. You can rotate the password, disable, or delete a share at any time.

## Validation deadlines on planning

Lot [validation deadlines](/projet/echeances-validation) appear on the timeline. Position them relative to the lot start (same day, X days before or after) to align client validation with the build schedule.

## In summary

Planning lets you:

- Show project services on a shared calendar
- Structure by phases and lots, with lot / company filters
- Anticipate dependencies between services
- Reorder items by priority
- Share with the client or via a password-protected link
- See validation deadlines on the timeline
