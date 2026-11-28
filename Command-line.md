# Command line

`mtk` does with files what the application does, without opening it: quick checks, conversions and pipelines. Lengths are in millimetres. `mtk <command> --help` shows every option.

| Command | Does |
|---|---|
| `mtk info` | Versions of the toolkit and of its geometry kernel |
| `mtk convert IN OUT` | Convert a model; the extension of OUT chooses the format (`.mtk`, `.glb`, `.gltf`) |
| `mtk stats FILE` | What a model holds and how large it is |
| `mtk tree FILE [--depth N]` | The structure of a model and the path of each entity, to name them in `mtk edit`, with the layer of each, its anchors and what each component follows |
| `mtk make box\|cylinder\|sphere\|cone\|torus … OUT` | A shape of exact geometry |
| `mtk combine union\|subtract\|intersect A B OUT` | A boolean operation between two shapes |
| `mtk simplify IN OUT [options]` | Simplify the meshes of a model (weld, small pieces, smoothing, reduction, normals) |
| `mtk edit IN OUT OPERATIONS…` | A sequence of edits, as the application makes them |

## mtk edit

Each operation is one argument, applied in order. PATH names an entity as `mtk tree` shows it; `.` is the model. Entities of the same name are told apart as `#2`, `#3`, as `mtk tree` shows them.

| Operation | Does |
|---|---|
| `import=FILE[@X,Y,Z]` | Bring a model in as a component, placed at a point |
| `move=PATH@DX,DY,DZ` | Move an entity |
| `rotate=PATH@DEGREES` | Turn an entity around the vertical through the middle of its bottom |
| `rename=PATH@NAME` | Rename an entity |
| `hide=PATH`, `show=PATH` | Hide or show an entity |
| `layer=PATH@NAME` | Put an entity on a layer, made if the model has none of that name; an empty NAME puts it on none |
| `delete=PATH` | Delete an entity |
| `anchor=PATH@NAME,X,Y,Z[,DEGREES][,local]` | Add an anchor to a component, at a point of the model, facing a direction (degrees from X around the vertical); with `local`, in the coordinates of its block |
| `view=PATH@NAME,X,Y,Z[,DEGREES][,local]` | Add a point of view to a component: the eyes at the point, looking that way |
| `attach=PATH@ANCHOR`, `detach=PATH` | Make a component follow an anchor, the path of the anchor beginning where the component is; or stop it |
| `simplify=PATH@PRESET` | Simplify an entity: `clean-up`, `fewer-lines`, `furniture-at-room-scale`, `background-object` |

Example: bring a chair into a room, simplify it, turn it and move it.

```sh
mtk edit room.glb out.glb "import=chair.glb@2000,1500,0" "simplify=chair@furniture at room scale" \
  "rotate=chair@90" "move=chair@0,300,0"
```

## mtk simplify options

| Option | Does |
|---|---|
| `--weld MM` | Weld vertices closer than this (default 0.01) |
| `--min-piece MM` | Remove the pieces smaller across than this |
| `--smooth N`, `--smooth-max-move MM`, `--smooth-keep-angle DEG` | Volume-keeping smoothing |
| `--keep PERCENT`, `--max-error MM` | Reduce the triangles, within a distance from the surface |
| `--crease DEG` / `--soften DEG` | Recompute the normals / merge those of a vertex closer than an angle |
| `--free-seams` | Let the reduction move the seams of the texture |
| `--merge` | One mesh per material in each block |
