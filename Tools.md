# Tools

The tool column, top to bottom. The hint at the bottom of the window always says what the next click does. Esc drops what a tool is doing; pressed again, it goes back to Select.

| Tool | Use |
|---|---|
| Select | Click to select; ⇧ or ⌘ click to add or take out; drag the selection to move it; double click a component to open its block in a tab; drag the handles of the face under the pointer to move or turn. See [[Keyboard and mouse]]. |
| Interact | Click a door, a drawer or anything animated to open or close it. |
| Eraser | Drag over edges, faces, components and meshes to erase them all when the button is let go, or click one. An edge goes with the faces it bounds. |
| Line | Click from point to point; type a length; the arrows or X Y Z lock an axis. A segment that closes a loop makes a face. |
| Rectangle | Click a corner, then the opposite one, or type the size (`1200, 800`). On a face, the rectangle splits it. |
| Circle | Click the centre, then the radius, or type it. |
| Arc | Click the start, the end (or type the chord), then how far it bulges. |
| Push/Pull | Click a flat face and pull it out or push it in, or type the distance. The new faces take its material. |
| Offset | Click a flat face to offset its outline inwards or outwards, or type the distance. |
| Move | Click a point of the selection, then where it goes, or type the distance or `X, Y, Z`. ⌥ moves a copy. |
| Rotate | Click the centre, where the angle starts, then the angle, or type it. Around the vertical unless an axis is chosen (arrows or X Y Z) or ⇧ takes the face under the pointer. The angle snaps to 90°, to the angles that leave the component square with the axes of the model, and to steps of 15°. ⌥ rotates a copy. |
| Scale | Click a point of the box of the selection, then where it goes: a corner scales it the same in every direction, the middle of a face along one axis, the middle of an edge along two; the point opposite stays. Type a factor (`2`, `0.5`) or a length (`500mm`) for the new size. ⌥ scales a copy. A shape of exact geometry scales the same in every direction only. |
| Paint | Pick a material (see [[Materials]]) and click the faces to paint; ⇧ paints every face of the shape. |
| Tape Measure | Click two points to measure, or an edge and a distance for a guide line. Edit › Delete Guides takes them all away. |
| Simplify | Double click a component to simplify its meshes, with a preview before and after and measures of what changes. |

Move, Rotate and Scale work on the selection, or else on what is clicked. Tab passes between Move and Rotate, keeping the point taken.

The tab of a model opened only to look at (as while walking) has Select and Interact only.
