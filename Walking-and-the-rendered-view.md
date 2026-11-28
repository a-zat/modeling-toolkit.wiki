# Walking and the rendered view

## Walking

The **Walk** button of the top bar (the figure) waits for a click on where to stand; the pointer is then a figure with a cross under its feet. The walk begins there, on the floor, and the inspector closes. Esc before the click cancels it.

- W A S D or the arrows walk, ⇧ runs, a drag looks around.
- The walk follows the ground, falling off edges and climbing steps up to 400 mm. Solid parts stop it, and it slides along them; doors that open let it through.
- A click opens or closes what is clicked, such as a door or a drawer, or sits at the point of view of a chair (see [[Anchors and points of view]]). A click works only inside the component that holds what moves, so a chair next to a table is sat on rather than extending the table.
- Esc stops walking.

Settings › Walking sets:
- collisions, gravity and how near the camera comes to solid parts;
- the camera height and the field of view;
- the walking speed, how much faster running is, and the look sensitivity.

## Movements

Models with animations, such as furniture with doors and drawers from a glTF file, list them in the **MOVEMENT** section of the properties of a component. Each movement is named after the part it moves, with a switch and a slider. The **All** switch in the header opens or closes all the movements within the selection.

The **Interact** tool, and a click while walking or in the rendered view, open and close them in the 3D view. Settings › 3D view › **Show interactive objects** marks with a dot what can be used.

## The rendered view

The **Rendered** display mode (the sun in the display modes of the top bar) shows the model under a sky, with a sun placed for the site and the time of day, clouds and a ground. Settings › Rendered view sets:
- the latitude of the site and the direction of north;
- the date;
- the clouds and the colour of the ground.

The other display modes are Shaded, Shaded with Edges and Wireframe, in the top bar and in the View menu. Settings › Appearance chooses the render style:
- **Standard**, lit by the materials;
- **CAD**, flat shades on white with thick dark outlines.

It also sets the widths of the edges and outlines.
