# 0016: Draw floor plans with WebGL under an SVG overlay

Status: Proposed

## Problem statement

A floor generated from a complex CAD drawing lags in the browser on an ordinary laptop. Zooming stutters, and
rotating the view or dragging a desk runs at a few frames a second. A floor plan that staff can't move around
smoothly isn't usable, however accurate it is. This record decides how the browser draws the floor so that
large floors stay smooth without changing what is drawn.

## Context

### How the floor is drawn today

- The browser downloads one floor model: walls, openings, spaces and furniture, in metres. It builds the
  picture itself. The [floor-plan pipeline](../architecture/floor-plan-pipeline.md) calls this stage Render.
- The prototype turns every wall stretch and every furniture part into a block, and draws each visible face
  of each block as its own SVG path, in one SVG, with D3.
- SVG has no depth buffer. The prototype therefore sorts all blocks from back to front in JavaScript every
  time the view or the layout changes, and rewrites the paths.
- Pan and zoom change one transform, but the browser then redraws every path.
- Some skins add a filter over the whole picture: a wobble for the sketch skin and a glow for the neon skin.

### What was measured

The measurements used the prototype in Chrome on a laptop with 24 GB of memory, on a floor of 1,427 walls,
816 furniture items and 79 spaces. That floor becomes 3,873 blocks, 12,103 faces and 12,187 SVG paths. The
display's limit is 60 frames a second.

| Action | Frames a second | Note |
| --- | --- | --- |
| Pan | 48 to 60 | 6.5 on the sketch skin, 20 on the neon skin |
| Zoom | 16 | 6.5 on the sketch skin, 10 on the neon skin |
| Hover across the floor | 46 | with 50 ms pauses |
| Wall-height slider | 3 | 149 ms of JavaScript and about 115 ms of drawing a frame |
| Rotate the view | 2 | 240 ms of JavaScript and about 245 ms of drawing a frame |
| Build animation | 7 | |
| Drag one desk in the layout editor | 11 | |
| Zoom with every item selected | 3 | each selected path carries its own filter |

Three findings explain the table:

- **Memory isn't the limit.** The page uses about 60 MB. The model is 244 KB.
- **Moving the picture costs a full redraw.** With every wall and furniture path hidden, zoom still reaches
  only 28 frames a second, because the blurred shadow and the tile grid are redrawn too. Strokes that keep
  their width under zoom halve the frame rate on their own.
- **Changing the view costs a full sort.** Rotating, moving a slider, the build animation and an editor drag
  each re-sort every block and rewrite every path on every frame.

Three experiments in the same page tested the alternatives on the same 12,103 faces:

| Experiment | Result |
| --- | --- |
| Move the finished SVG as one layer during a gesture | 60 frames a second, soft until redrawn |
| Draw the faces with Canvas 2D | about 22 ms a frame, 35 frames a second |
| Draw the faces with WebGL2, as 25,280 triangles | under 1 ms a frame, 60 frames a second |

### What must not change

- **Accuracy.** The same model and the same geometry are drawn.
- **D3 stays.** It handles pan and zoom, and draws the labels, outlines and panels.
- **The skins stay.** Each named look keeps its colours and shading.
- **The layout editor stays.** Select, lasso, drag, rotate and duplicate keep working.

## Options

### Option A: Optimised SVG

Keep one SVG. Move it as a single layer during gestures, drop the costly strokes and filters while moving, and
cache more of the sort.

**Pros**
- The smallest change, and every existing test and tool keeps working.
- Pan and zoom reach 60 frames a second, as the experiment showed.

**Cons**
- Rotate, sliders, the build animation and editor drags still sort and rewrite 12,000 paths a frame. They
  stay at 2 to 11 frames a second.
- The picture is soft during a zoom until it is redrawn.
- A floor twice the size is twice as slow again.

### Option B: Canvas 2D

Draw the faces on a canvas with the browser's 2D drawing calls, sorted in JavaScript as today.

**Pros**
- No shaders. The drawing code stays close to today's.
- About twice as fast as SVG for a full redraw.

**Cons**
- 35 frames a second on the measured floor, before strokes and effects.
- Still no depth buffer, so the JavaScript sort stays on every frame that changes the view.
- Hover and selection need their own hit testing, as with WebGL, for a smaller gain.

### Option C: WebGL2 under an SVG overlay

Draw walls, floors and furniture on a WebGL2 canvas with a depth buffer. Keep labels, hover and selection
outlines, and the editor's lasso in an SVG on top. D3's zoom drives both.

**Pros**
- Under 1 ms a frame on the measured floor, with room for floors many times larger.
- The depth buffer replaces the JavaScript sort. The view angle, wall height, cutaway height and build
  progress become inputs to the shader, so changing them redraws without rebuilding anything.
- No new dependency. D3 keeps the work it does well.

**Cons**
- Shaders, outlines and picking are new code to write and maintain.
- Tests that count SVG paths must change.
- Whole-picture filters, such as the sketch wobble, can't run while the picture moves.
- A browser without WebGL2 needs a fallback.

### Option D: A 3D library

Use a general 3D library, such as three.js, for the same design as option C.

**Pros**
- Cameras, picking and outlines are provided.
- Widely known, with many examples.

**Cons**
- A large new dependency, about 170 KB compressed, for a scene of flat-coloured blocks.
- Its camera and material model would sit beside the prototype's own projection, and the two must agree
  exactly for the SVG overlay to line up.
- Upgrades become a maintenance task.

### Option E: Image tiles drawn by the server

The server draws each floor as tiles of images at several zoom levels. The browser shows them as a map.

**Pros**
- The browser's cost no longer depends on the floor's size.
- Works on any device.

**Cons**
- One set of tiles per view angle, skin, wall height and cutaway. Free rotation and the build animation
  are lost.
- The layout editor needs a second, live renderer anyway.
- The server takes on drawing, storage and invalidation.

### Keep the current approach

This isn't viable. The prototype's own notes put the SVG renderer near its limit at about 1,100 blocks, and
real floors have several times that.

## Recommendation

**Option C, with option A's fixes shipped first.**

- C is the only option that removes both costs: the browser's redraw and the JavaScript sort. It measured
  more than 20 times faster than Canvas 2D on the same faces.
- A's fixes are small and safe. They make pan and zoom smooth straight away, and they stay useful afterwards
  as the fallback for browsers without WebGL2.
- B keeps the sort, so it doesn't fix the slowest actions.
- D adds a large dependency for a scene simple enough to draw directly.
- E gives up rotation, the animation and live editing.

The trade-off accepted is new drawing code to own: shaders, outlines and picking.

## Decision

![Floor plan renderer](../architecture/diagrams/floor-plan-renderer.drawio.svg)

### What draws what

- **One scene interface.** The page talks to a scene: render, fit, focus, select, set furniture, set lasso.
  Two renderers implement it.
- **The WebGL renderer** draws the floor's solids:
  - floors and tiles;
  - walls, doors and glazing;
  - furniture;
  - the ground shadow.
- **The SVG overlay** sits on top and draws what is few in number and benefits from text and crisp strokes:
  - space and people labels;
  - hover and selection outlines;
  - the editor's lasso and guides.
- **D3 keeps:**
  - pan and zoom, as one transform that both layers follow;
  - the overlay's drawing;
  - the side panels.
- **The SVG renderer** remains as the fallback when WebGL2 is unavailable. It carries option A's fixes.

### How the WebGL renderer works

- **Geometry is built once per change, not per frame.** The existing block builders produce the blocks. The
  renderer turns them into triangle and outline buffers, keyed by item.
- **Depth comes from the depth buffer.** Nothing is sorted in JavaScript, except that glazing is drawn after
  the opaque faces.
- **View changes are shader inputs:**
  - the view angle and elevation;
  - pan and zoom;
  - wall height and cutaway height;
  - build progress.
- **Shading and colour come from the skin's tokens,** as now. A skin change rewrites colours, not geometry.
- **Picking uses an id buffer.** Each space and item is drawn in a unique colour to an off-screen target, and
  the pixel under the pointer is read. Nothing is hit-tested against every shape.
- **Editor moves rewrite only the moved items' buffers.**
- **Whole-picture effects apply only at rest.** The sketch wobble and the neon glow are applied to the canvas
  when the picture is still, and dropped while it pans, zooms, rotates, animates or is edited.

### Option A's fixes, shipped first

- Move the picture as one layer during pan and zoom, and redraw it sharply when the gesture ends.
- Set stroke widths from the zoom level, instead of strokes that keep their width under zoom.
- Turn filters and the shadow blur off during every movement.
- Draw the shadow and the tile grid cheaply.
- Show selection with a colour change, not a filter per path.
- Stop hit testing and tooltip layout during gestures.

### Budgets

Measured in Chrome on the reference laptop, on a generated floor of about 1,400 walls and 800 furniture items:

| Action | After option A's fixes | After the WebGL renderer |
| --- | --- | --- |
| Pan and zoom, every skin | 50 frames a second or better | 50 or better |
| Pan and zoom, every skin, 95% of frames | no longer than 34 ms | no longer than 34 ms |
| Rotate, sliders, build animation | unchanged | 50 or better |
| Editor drag | unchanged | 50 or better |
| Longest single frame during any action | | 100 ms |
| First picture after the model arrives | | 1 s |

The 34 ms row catches stutter that an average frame rate hides: it is two frames of a 60 Hz display.

A change that misses a budget isn't done.

### Implemented now, and planned

**Implemented now, in the prototype:** nothing yet. This record comes before the work.

**Planned, in order:**
1. a generated large floor and an interaction trial that measures every action in the table;
2. option A's fixes;
3. the WebGL renderer and the overlay;
4. compressing the model in transit and letting the browser revalidate it.

## Consequences

- **Easier:**
  - Large floors stay smooth, with room to grow.
  - Rotation, sliders and the build animation cost the same on any floor.
  - New view controls are shader inputs, not new sort cases.
- **Harder:**
  - Two renderers to keep in step until the fallback can be dropped.
  - Drawing bugs need WebGL knowledge to diagnose.
  - Browser tests must read the scene's own counters, not SVG paths.
- **Follow-up:**
  - Decide when the SVG fallback can be removed.
  - Decide whether very large campuses need coarser furniture at low zoom.

## Constraints

- The overlay and the canvas must use the same projection, or labels and outlines drift from the floor.
- WebGL2 is required for the fast path. Browsers without it get the SVG renderer.
- Not yet confirmed:
  - frame rates on integrated graphics older than the reference laptop;
  - frame rates on phones and tablets;
  - how the sketch skin's hatching looks when drawn by a shader.

## Verification

- An interaction trial drives pan, zoom, rotate, the sliders, the build animation, hover and editor drags on
  the generated large floor, and fails when a budget is missed.
- Screenshots of every skin at rest, before and after, are compared.
- Labels and outlines are checked against the floor at several zoom levels and angles.
- The fallback is checked with WebGL2 turned off.

## References

- spaceweave [floor-plan pipeline](../architecture/floor-plan-pipeline.md)
- WebGL2 specification: https://registry.khronos.org/webgl/specs/latest/2.0/
- MDN, WebGL best practices: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- MDN, `vector-effect`: https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/vector-effect
- web.dev, Rendering performance: https://web.dev/articles/rendering-performance
- D3 zoom: https://d3js.org/d3-zoom
- three.js: https://threejs.org/
