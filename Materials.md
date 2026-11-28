# Materials

A material has a colour, how metallic and how rough it is, and an optional texture. On shapes of exact geometry, the texture covers a given size in millimetres and repeats; meshes map it through texture coordinates of their own. Materials belong to faces: a shape can have a material on each face, a mesh has one.

## The picker

The **Paint** tool, and the **Material** field in the properties of a selection, open the picker:

<img src="images/material-picker.png" alt="The material picker: the materials of the project, the library by category, and a custom colour" width="320">

- **In this project**: the materials the model already has, the first one, crossed, being the default material, which takes the paint away. A textured material shows its texture, tinted by its colour, as the view does.
- **Library**: materials by category (Matte, Glossy, Metal, Glass, Wood, Stone); one chosen is added to the project.
- **Custom**: any colour, with its roughness.

The swatches of materials also show their texture in the properties, in the status bar while painting, and in the menus that choose the materials of [[Variants]].

## Painting

With the Paint tool, click a face of a shape to paint it, with ⇧ all the faces of the shape, or click a mesh. With faces, a shape or a mesh selected, the **Material** field in the properties paints them at once.
