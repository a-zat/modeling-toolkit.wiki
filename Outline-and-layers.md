# Outline and layers

The outline, at the top right, shows the model in two ways, chosen by the switch in its header: **Structure** and **Layers**.

## Structure

The model, then its components and their blocks, nested as they are placed. A component shows its name, and the name of its block in grey when it differs. Shapes show how many solids and faces they have.

- Click a node to select it; ⇧ click selects a range, ⌘ click adds or takes out one node.
- Drag a component onto another node to move it into that block, or below the rows to move it into the model; it stays where it is in the model.
- The eye of a node shows or hides it.

Right click on a node:

| Item | Does |
|---|---|
| Rename (F2, double click on the name) | Renames it; a block used in one place only is renamed with it |
| New block inside | Adds an empty block in it and opens it in a tab |
| Duplicate | Adds a copy next to it, placing the same block |
| Move out of … | Moves a component out of the block it is in, one level up |
| Make component | Makes the nodes selected one component: several entities, or a loose mesh or shape |
| Open block | Opens its block in a tab, as a double click in the 3D view |
| Delete (⌫) | Deletes the nodes selected; a component that holds other things asks first |

## Layers

![The outline showing the layers of the model, with how many entities each holds](images/layers.png)

An entity is on one layer at most, or else on that of the nearest component above it. A hidden layer leaves out of the 3D view what is on it, with everything that places. Layers do not change materials.

- **+ Layer** adds one. Each layer lists its entities; *No layer* lists those on none, last.
- The eye of a layer shows or hides it; a right click renames or deletes it.
- The properties of the selection put it on a layer, or on a new one, with the **Layer** menu.
