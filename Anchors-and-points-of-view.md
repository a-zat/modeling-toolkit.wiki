# Anchors and points of view

## Anchors

An **anchor** is a named place in a block, such as the end of a table where a leaf goes, or the shelf a lamp stands on. Another component can **follow** it: it keeps its offset from the anchor wherever the component holding the anchor is moved or animated. Chairs go with the leaf of a table that extends, and a lamp stays on its shelf.

- Select a component and press **+ Anchor** in its properties, then click on the component in the 3D view where the anchor goes.
- The **ANCHORS** section lists the anchors of the component, each with its name, its position X, Y, Z and the way it faces, in degrees; edit them there, or remove one with its ×.
- Select the component that is to follow, and choose the anchor in its **Follows** field.

## Points of view

A **point of view** is an anchor to look from: the eyes at a height above the place clicked, looking the way it faces, as when seated in an armchair.

- **+ Point of view** in the properties, then a click on the component.
- The walking figure beside a point of view looks from it, walking.
- Walking, a click on a component with a point of view sits there; Q and E turn, and Esc or a click on nothing stands up where the walk was. See [[Walking and the rendered view]].

Anchors and points of view are kept in the native format and in the extras of glTF files, and can be added from the command line (`mtk edit … anchor=` and `view=`, see [[Command line]]).
