# Components and blocks

A **block** is a piece of the model defined once: its shapes, meshes, guides, anchors and the components inside it. A **component** places a block in the model, or in another block, with its own position, rotation and scale. The same block can be placed many times: change the block and every component that places it changes with it. Each component has a name of its own; the outline shows the name of its block in grey beside it when the two differ.

The model itself is a block too, the one at the top of the outline.

## Editing a block in its tab

A double click on a component, or **Open block** in its menu, opens its block in a **tab** of its own, beside the tab of the model. The tab shows only that block, at its origin, with its own outline, selection, tool and undo.

![The block of a wardrobe in its tab, with its sets of variants in the properties](images/block-tab-variants.png)

- The tab edits a copy of the block. **Save Block** puts the changes into the model in one step, which the model can undo; it first tells what saving would break, such as an animation that moves a part taken away. **Discard Changes** drops them.
- Closing a tab with changes asks whether to save them.
- A block opened from the tab of another opens in a tab too, and is saved into the copy of the block around it.
- With **Apply changes to blocks at once** (Settings › Editing), the tab edits the block in the model directly, its edits undone with those of the model, without Save Block or Discard Changes.
- **New block inside**, in the menu of the outline, makes an empty block and opens it in its tab; saving adds it to the model.

## Properties of a component

Select a component to see in the properties:
- its name, the name of its block and its layer;
- the option it shows of each set of variants of its block (see [[Variants]]);
- its position, its number of entities and its size;
- its anchors and points of view (see [[Anchors and points of view]]);
- the anchor it follows;
- its movements, when it has animations.

Renaming the block renames it for every component that places it.
