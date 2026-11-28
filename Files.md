# Files

## The native format, `.mtk`

A zip archive holding a manifest in JSON, one binary file per mesh, one file per shape of exact geometry, and the textures as images. It keeps everything the application makes:
- blocks and components, shapes, meshes, guides and materials;
- layers, anchors, attachments and points of view;
- animations;
- variants, with the materials they replace and the parts they hide.

It is at version 9. Files of versions 3 to 8 are still read, as they lack only what came after.

## glTF, `.glb` and `.gltf`

- **Open** reads a glTF file. **Import** (⇧⌘I, or the third button of the top bar) brings one into the open model as a component.
- **Save As** with the `.glb` extension writes one.
- With **Open and save glTF directly** (Settings › Files), `.glb` files are opened and saved as they are, instead of being converted to the native format; saving warns about what glTF cannot hold.

A glTF file saved by the application keeps its structure and names:
- the scene names the model, and its nodes are the entities of the model;
- a mesh used in several places is one node;
- the names of nodes that hold only geometry are kept.

What glTF has no place for goes in the extras of its nodes and scene:
- layers, hidden entities, anchors, attachments and points of view;
- variants (see [[Variants]] for what other programs see of them).

The application reads glTF files with their animations, including tables whose leaves are scaled to nothing at rest. Of the materials, it reads the base model only: colour, metallic, roughness and the colour texture.
