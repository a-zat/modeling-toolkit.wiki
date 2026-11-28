# Variants

A block can offer choices to the components that place it: the covering of an armchair, the finish of a wardrobe, its doors hinged or sliding. Each choice is a **set** of variants, with **options**. Each component shows one option of each set, the first when it chose none. Two armchairs of the same block can then be covered differently, while staying one block.

An option can:
- **replace materials** of the block, and of the blocks inside it, with other materials;
- **hide parts** of the block, with everything they hold, such as the hinged doors when the doors are sliding.

## Choosing an option

Select a component. The properties show a menu for each set of its block; choose the option it shows. With several components of the same block selected, the choice goes to all of them.

![A wardrobe with sliding doors chosen in its Doors menu](images/choose-variant.png)

## Making the sets and options

Open the block in its tab (double click a component of it) and select the block at the top of the outline. The **VARIANTS** section of the properties edits its sets:

- **+ Set** adds a set, with one option, *As it is*. Name the set by its first field.
- **+ Option** adds an option to the set, shown at once in the view of the tab. The eye beside an option shows it in the view; the view of the model keeps the options each component chose.
- **+ Material** chooses a material of the block that the option replaces. A row then shows that material and, after the arrow, the material shown in its place, with a swatch of each; click it to choose another. The × keeps the material as it is.
- Under each option, a row with a crossed eye lists each part it hides, by its path from the block, such as *Left column › Left door*. The × shows it again.
- Renaming a set or an option keeps the choices of the components; removing one makes them show the first option.

Save the block for the model to take the changes.

## Hiding parts in an option

In the tab of the block, select the parts, one or several, in the 3D view or in the outline. Their properties show **SHOWN IN VARIANTS**: for each set, the options that show them, ticked. Untick an option to hide the parts in it; the view of the tab shows that option at once. Tick it again to show them.

![The two doors of a column selected: shown in the hinged option, hidden in the sliding one](images/shown-in-variants.png)

A part can be any component inside the block, at any depth. A part hidden takes with it everything it holds. Parts that no option of any set shows are still in the block: animations and anchors that refer to them keep working.

## In files

- The native format keeps the sets, the options, the materials they replace, the parts they hide and the choice of each component.
- A glTF file keeps them in the extras of its nodes. The materials replaced are also written as `KHR_materials_variants`, so other programs that read that extension offer each option, named *set: option*. Other programs show every part, as glTF has no standard way to hide a part in one variant only.
- The parts hidden are kept in glTF when they are components; loose meshes hidden by an option are kept only in the native format.
- A glTF file from another program with `KHR_materials_variants` is read with one set, *Variants*, on the model: *As it is*, then one option for each variant of the file.
