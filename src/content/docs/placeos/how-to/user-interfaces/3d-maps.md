---
id: 3d-maps
title: 3D Map View
sidebar_position: 2
description: Convert an SVG level map to a 3D view and let people switch between 2D and 3D
---

# 3D Map View

A level map in PlaceOS is a 2D SVG drawing. You can give that drawing a 3D view, in which walls, desks and furniture stand up from the floor. People can then switch between 2D and 3D wherever the map is shown.

You convert a map once, in Concierge. PlaceOS works out most of the 3D view from the drawing, and you check the result and fix anything it got wrong.

![A level map in 2D](assets/3d-maps/workplace-2d.jpg)

![The same level map in 3D](assets/3d-maps/workplace-3d.jpg)

## Before you start

- The level needs an SVG map. See [SVG Map Creation](../svg-map-creation) for how to draw one.
- You need access to **Map Management** in Concierge.
- Converting to 3D must be turned on. It is on unless the Concierge setting `maps.disable_3d_conversion` is set for your organisation or building. When it is set, Map Management has no **Convert to 3D** button. Maps that already have a 3D view keep it.
- The 3D view needs a browser with WebGL. On a device that cannot draw 3D, the map stays in 2D.
- A map with no 3D view works as it always has. Nothing changes for a level until you convert its map.

## Convert a map to 3D

1. In Concierge, open **Map Management**.
2. Find the level and select **Convert to 3D** in its row. It is the cube button next to the edit button.

   ![Map Management with the Convert to 3D button and the 3D badge](assets/3d-maps/map-management-list.jpg)

3. PlaceOS reads the drawing and builds the 3D view. This takes a moment. The page then shows the result, with a count of what it found under **On this map**.

   ![The 3D editor for a level map](assets/3d-maps/convert-page.jpg)

4. Check the result. Turn and zoom the preview and look for anything that is wrong: a wall that stayed flat, a rug that became a block, a desk that was missed.
5. Fix what is wrong. See [Fix the result](#fix-the-result).
6. Select **Save**.

The level now has a **3D** badge in Map Management, and its button reads **Edit 3D view**. People see the 2D/3D switch on that map the next time it loads.

Saving does not change how the map looks in 2D. It adds information to the same SVG file, and the save is recorded in the map's history.

## Fix the result

Everything on the map has a type. The type decides how it is drawn in 3D.

| Type | In 3D | Starting height |
| --- | --- | --- |
| Wall | A solid wall | 0.3 m |
| Glass wall | A see-through wall | 0.3 m |
| Low wall | A partition or divider | 0.2 m |
| Desk or table | A raised block in its booking colour | 0.4 m |
| Seating | A raised block | 0.25 m |
| Furniture | A raised block | 0.3 m |
| Bookable space | The coloured area of a room, drawn on the floor of the room | On the floor |
| Label or icon | Stands upright and turns to face the viewer, so it stays readable | On the floor |
| Flat | Part of the floor | On the floor |

Everything starts low and not at its real height. Real walls are about 2.7 m high, and at that height they hide the rooms behind them when the map is tilted. Low walls and furniture keep the floor easy to read.

The 3D view also softens the colours of the drawing. The floor is drawn paler, and walls, seating and furniture are lightened, so the booking colours stand out. Desks keep their colour, because it shows their booking status.

### Change what something is

- **Select one part:** click it in the preview. Shift-click to add more parts to the selection.
- **Select parts that look the same:** select one, then choose **Select similar**.
- **Select everything of one type:** click its chip under **On this map**.
- **Select a whole layer:** use the **Layers** list. It follows the groups in the SVG file. Expand a group to see what is in it.

A panel shows what is selected. Choose a type in the panel to change it. For a raised type you can also set a height for the selection.

![A selected table and the panel that sets its type and height](assets/3d-maps/convert-selection.jpg)

In the **Layers** list you can also set the type of a whole layer from its drop-down. The eye button hides a layer in the preview so you can reach what is under it. Hiding a layer does not change the saved map.

### Heights and scale

- **Heights** sets the height of each type across the whole map. A part you gave its own height keeps it.
- **Map width** is the real width of the whole drawing in metres. PlaceOS estimates it, because an SVG has no real-world scale. All heights are drawn in proportion to it, so correct it if walls and furniture look too tall or too short for the building. It does not need to be exact.

### Other actions

- **Undo** and **Redo** step through your changes. Ctrl+Z and Ctrl+Shift+Z do the same.
- **3D** and **Plan** switch the preview between the tilted view and a view from straight above.
- **More options > Detect again** throws away the current 3D view and works it out again from the drawing.
- **More options > Remove 3D view** takes the 3D view off the map. After you save, people see the map in 2D only. The drawing is not changed.
- **Discard** goes back to the map as it was last saved.

On a narrow screen the page has two tabs, **Map** and **Details**. The preview also works from the keyboard: the arrow keys move the map and `+` and `-` zoom.

## How PlaceOS works out the 3D view

The detection is a set of rules. It does not use AI. It looks at three things, in this order.

### 1. What PlaceOS already knows

- An element whose ID is the map ID of a bookable desk is a **Desk or table**.
- An element whose ID is the map ID of a bookable room, or follows the pattern `area-<name>-status`, is a **Bookable space**.
- Elements bound to parking spaces and points of interest stay **Flat**.

### 2. The names in the drawing

PlaceOS reads the ID and layer name of each element and of the groups around it. A name is split into words at spaces, dashes, underscores and capital letters, so `Glass_Partitions` and `glassPartitions` read the same. The nearest name that matches wins.

| Type | Words that match |
| --- | --- |
| Wall | wall, walls, skeleton, outline, outlines, boundary, perimeter, structure, column, columns, pillar, pillars, stroke, strokes, core, shell, facade |
| Glass wall | glass, glazing, window, windows |
| Low wall | partition, partitions, divider, dividers |
| Desk or table | desk, desks, table, tables, workstation, workstations, workpoint, workpoints, bench, benches |
| Seating | chair, chairs, seat, seats, seating, stool, stools, sofa, sofas, couch, couches, lounge, lounges, armchair, armchairs, ottoman, ottomans, booth, booths |
| Furniture | furniture, furn, storage, cabinet, cabinets, cupboard, cupboards, locker, lockers, shelf, shelves, shelving, joinery, kitchen, kitchenette, counter, counters, plant, plants, planter, planters, rack, racks, appliance, appliances, fixtures, equipment, printer, printers, fridge |
| Label or icon | label, labels, name, names, text, texts, signage, sign, signs, icon, icons, tag, tags, title, titles, words, annotation, annotations, legend, logo |
| Flat | base, background, bg, floor, flooring, blank, blanks, highlight, highlights, zone, zones, booking, bookings, area, areas, space, spaces, room, rooms, status, shadow, shadows, neighbourhood, carpet, parking, stair, stairs, lift, lifts, elevator, elevators, void, atrium, grass, road, roads |

Common misspellings of "furniture" and "signage" are also recognised. A name with no matching word leaves the element **Flat**.

### 3. The shapes themselves

- A shape that is mostly see-through stays flat. This keeps shadows and tints on the floor.
- A filled shape that covers more than 40% of the map is the floor.
- A small solid mark drawn on top of a desk or other furniture is a label or icon.
- A see-through area drawn over furniture and larger than it is a bookable space, even with no room ID.
- A see-through area with a label or icon on it stays on the floor, even in a layer named for labels. So does an outline drawn around that area. This keeps the floor of a lift flat while its icon stands upright.
- All `<text>` elements are labels.
- If no layer is named as walls, the lines that are clearly thicker than the rest are taken as walls.

### Scale

PlaceOS estimates the scale from the size of the seats or desks it found, and otherwise assumes the building is about 45 m across. This is a starting point. Set **Map width** if it is clearly wrong.

## Draw a map that converts well

A map converts with little or no fixing when its layers are named for what they hold. The layer names in [SVG Map Creation](../svg-map-creation) already follow this.

- Keep walls in their own layer, named `walls`, `skeleton` or `outline`.
- Keep desks, chairs and other furniture in layers named for them, such as `tables`, `chairs` and `furniture`.
- Give each bookable desk the ID that PlaceOS uses for it, such as `table-01.001`.
- Give the status area of each bookable room an ID in the form `area-<room>-status`.
- Keep room names and icons in a layer named `names`, `labels`, `icons` or `signage`.
- Draw shapes as closed, filled outlines. A filled shape becomes a solid block. A wall can also be a plain line with a stroke.

A map with no useful layer names still converts, but less of it is raised automatically. You then set the types by hand on the convert page.

A scanned or traced architectural drawing is not a PlaceOS map. It has no layers to read, so the result is poor. Redraw it as an SVG map first.

## Use the 3D view

On a map that has a 3D view, the map controls show a **3D** button. This is the case in the Workplace app on the **Spaces** page, and on other maps that have their own zoom controls.

![The map controls in 3D](assets/3d-maps/workplace-3d.jpg)

- **3D / 2D** switches the view. The first switch to 3D downloads the 3D viewer, which takes a moment. The switch is animated: the flat map tilts and its walls and furniture rise, so you can follow a place from one view to the other. On a device set to reduce motion, the view changes at once.
- **Rotate left** and **Rotate right** turn the map.
- **Lock to isometric view** fixes the tilt and removes perspective, which gives a clean, even view of the floor. While it is locked you can still move, zoom and turn the map. The rotate buttons turn it from corner to corner, and the map turns about its middle.
- **Zoom in**, **Zoom out** and **Reset** work as they do in 2D.

![The isometric view](assets/3d-maps/workplace-isometric.jpg)

With a mouse, drag to move the map, scroll to zoom, and right-drag to turn or tilt it. On a touch screen, drag with one finger to move the map, and use two fingers to zoom and turn it.

Booking colours, tooltips and selection work the same in 3D as in 2D. A desk is drawn in its status colour, and a room shows its status colour on its floor. Something you can click or tap to book gets an outline when the pointer is over it.

Where labels would sit on top of each other, the smaller one is hidden. It shows again when you zoom in.

The choice of 2D or 3D, and of the isometric lock, is remembered in the browser. A map opens in 2D for a person who has not chosen 3D. A level with no 3D view always opens in 2D and shows no 3D button, and the choice returns on the next level that has one.

## Keep the 3D view when a map changes

The 3D view is stored in the SVG file of the map. What happens to it depends on how the map changes.

| Change | What happens to the 3D view |
| --- | --- |
| Edit the map in the Concierge map editor | It is kept. Parts you add are flat until you give them a type on the convert page. If a save would remove the 3D view, the editor asks first. |
| Restore unsaved work in the map editor from before the conversion | It is removed. The editor warns you before it restores the work. |
| Publish the level from Map Studio | It is removed, because Map Studio writes a new SVG file. Map Studio warns you before it publishes. Convert the new map again. |
| Give the level a different map file | It is removed, unless the new file already has a 3D view. Convert the new map. |
| **Remove 3D view** on the convert page | It is removed. The drawing is not changed. |

To put a 3D view back, open **Map Management** and select **Convert to 3D** again.

## How the 3D view is stored

This section is for people who edit SVG files by hand or with scripts.

The conversion adds attributes to the SVG and changes nothing else.

| Attribute | Where | Meaning |
| --- | --- | --- |
| `data-3d-unit` | The root `<svg>` element | SVG units per metre. Its presence means the map has a 3D view. |
| `data-3d-kind` | An element or a group | The type: `wall`, `glass`, `partition`, `desk`, `seat`, `furniture`, `space`, `label` or `flat`. |
| `data-3d-height` | With `data-3d-kind` | Height in metres, up to 20. |
| `data-3d-base` | Optional | Metres between the floor and the bottom of the element. |

A type set on a group applies to everything in the group, unless something inside has its own.

```xml
<svg viewBox="0 0 1600 600" data-3d-unit="50.4">
    <g id="walls" data-3d-kind="wall" data-3d-height="0.3">
        <path d="..." />
    </g>
    <rect id="table-01.001" data-3d-kind="desk" data-3d-height="0.4" ... />
    <rect id="area-1.03-status" data-3d-kind="space" data-3d-height="0" ... />
</svg>
```

Because the 3D view is part of the file, a copy of the map file keeps it, and so does a map moved to another level or another system.

## Limits

- Each map is converted one at a time.
- An SVG has no real-world scale, so the scale is an estimate.
- Shapes drawn with `<use>` stay flat.
- The 3D view shows one level at a time.
- In a small room, the wall nearest the viewer can hide much of the room's status colour. Turn the map, or switch to 2D.
- The 3D view is not available in the native mobile app, or on maps drawn by MapsIndoors or Cisco Spaces.
