# Keyboard and mouse

On Windows and Linux, read Ctrl for ⌘ and Alt for ⌥. Keys typed in a text field (a name, a measurement) go to the field, not to the commands below.

## Files and editing

| Keys | Does |
|---|---|
| ⌘N | New model |
| ⌘O | Open a model |
| ⇧⌘I | Import a model into the open one, as a component that follows the pointer until a click places it |
| ⌘S / ⇧⌘S | Save / Save as |
| ⌘Z | Undo |
| ⇧⌘Z or ⌘Y (Ctrl+Y or Ctrl+Shift+Z) | Redo |
| ⌘X / ⌘C / ⌘V | Cut / copy / paste; what is pasted follows the pointer until a click places it, Esc takes it out |
| ⌫, ⌘⌫, Delete | Delete the selection; a component that holds other things asks first |
| ⌘K | Command palette: every command by name |
| F2 | Rename the node selected in the outline |
| Esc | See below |
| ⌃Q | Quit at once, without asking to save |

**Esc**, one step at a time:
1. It closes the settings.
2. It stops placing an anchor.
3. Seated at a point of view, it stands up; walking, it stops the walk.
4. It drops what the tool is doing, and the tool stays.
5. With the select tool, it clears the selection.
6. With any other tool that has nothing left to drop, it goes back to the select tool.

## In the 3D view

| Gesture | Does |
|---|---|
| Drag | Orbit around the point under the pointer |
| ⇧ drag, right-button drag, two-finger press on a trackpad | Pan |
| Scroll, pinch | Zoom |
| ⌘ drag | Select in a window: left to right takes what is wholly inside, right to left what it touches; with ⇧, adds to the selection |
| Click | Select (select tool); a click on nothing clears the selection |
| ⇧ click or ⌘ click | Add to the selection, or take out of it |
| Drag on the selection | Move it from the point pressed, snapped, to where it is let go (select tool) |
| Double click on a component | Open its block in a tab of its own (see [[Components and blocks]]) |
| W A S D | Glide the camera over the ground: forward, left, back, right (⇧ faster) |
| Q / E | Turn the camera around the vertical through the point it looks at |
| Right click | Menu of what can be done with what is under the pointer: Open block, Interact, Move, Rotate, Scale, Simplify, Hide, Copy, Cut, Delete, Paste |
| Click on the ViewCube | Turn to that view |

With **Orbit with the middle button** on (Settings › Editing), as for a mouse: the middle button orbits, ⇧ with it pans, and a drag with the left button selects in a window.

## While a tool works

| Keys | Does |
|---|---|
| → or X | Lock on the red axis (X); again to unlock |
| ← or Y | Lock on the green axis (Y) |
| ↑ or Z | Lock on the blue axis (Z) |
| ↓ | Lock parallel to the edge last pointed at |
| Digits | Type a measurement: a length, an angle, a factor; Enter applies it |
| `500, 0, 120` | With Move: move by X, Y and Z (also `500; 0; 120`) |
| ⌥ (held) | Move, Rotate, Scale: work on a copy, the original stays |
| ⇧ (held) | Rotate: take the plane of the face under the pointer instead of the horizontal. Paint: paint all the faces of the shape |
| Tab | Pass between Move and Rotate, keeping the point taken |
| Esc | Drop what the tool is doing |

## Handles of the selection (select tool)

One component selected is framed by its box. The handles show on the face of the box under the pointer, and stay while the pointer is near its sides:

| Handle | Drag to |
|---|---|
| Square, at a corner | Move anywhere, snapping to points, edges and faces |
| Square, at the middle of the face | Move along X, Y or Z only |
| Curved arrow, lying on the face | Turn around the normal of that face, snapping to 90°, to the angles that leave it square with the axes, and to steps of 15° |

A component turned slides along its own axes too. Several things selected are framed by one box around them all, without handles, and what is selected is tinted, what was selected last more strongly.

![Two armchairs and a table selected together, tinted, in one box](images/multiple-selection.png)

## Snapping

The pointer snaps to endpoints, middles of edges, points on edges and faces, the origin, the axes, guides, and the centre of a circle or an arc pointed at lately (or of one around a face pointed at), shown by a cross. Drawing or measuring from a point, the pointer on an edge snaps where an axis from that point crosses it. Moving along an axis onto a face, the point is where the axis crosses the face. What a tool moves is looked through, so the point snaps to what is behind it. Each kind of snap can be turned off in Settings › Editing.

## Walking

| Keys | Does |
|---|---|
| W A S D or the arrows | Walk |
| ⇧ (held) | Run |
| Drag | Look around |
| Click | Open or close what is clicked, such as a door; on a chair, sit at its point of view |
| Q / E | Seated, turn |
| Esc | Stand up; then stop walking |
