# 3D Software Renderer in Python

A 3D engine written from scratch in Python, using no OpenGL, no GPU, and no game engine. Everything — from matrix math to perspective projection — is done in pure Python/NumPy and drawn to screen via Pygame.

Built to actually understand how 3D rendering works at the math level, not just call a library.

---

## Screenshot

![T-34 tank wireframe rendered by the engine](screenshots/preview.png)

*T-34 tank model rendered in wireframe. The FPS counter in the title bar is the only HUD — no overlays, no shading, purely draw calls from Pygame.*

---

## What it does

- Loads `.obj` model files and parses vertices and faces manually
- Transforms geometry using 4x4 homogeneous matrices (translate, rotate, scale)
- Projects 3D points onto a 2D screen using a perspective projection matrix
- Renders the model as a wireframe using Pygame's draw calls
- Supports a free-roam camera with yaw and pitch
- Includes an Axes helper (X/Y/Z lines) to visualize orientation

---

## Rendering Pipeline

Every frame, the vertices go through this chain:

```
 .obj file
     |
     v
 [3D Vertices in world space]
     |
     |  @ camera matrix (translate + rotate)
     v
 [Camera space]
     |
     |  @ projection matrix (perspective divide)
     v
 [Clip space]
     |
     |  / w  (perspective divide)
     v
 [NDC space]
     |
     |  @ to_screen_matrix (scale to pixel coords)
     v
 [Screen space  ->  pg.draw.polygon()]
```

All matrix multiplications are done with NumPy using row-vector convention (`vertex @ matrix`), so the matrices are transposed relative to what you'd see in most textbook formulations.

---

## Controls

| Key | Action |
|-----|--------|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Strafe left / right |
| `Q` / `E` | Move up / down |
| Arrow keys | Rotate camera (yaw / pitch) |
| Close window | Quit |

---

## Tech Stack

| Thing | What it's used for |
|---|---|
| Python 3 | Everything |
| Pygame | Window creation, input polling, 2D draw calls |
| NumPy | 4x4 matrix construction and batch vertex transforms |

No OpenGL. No shaders. No external 3D library. The projection matrix and camera matrix are written by hand.

---

## What this demonstrates

- How perspective projection actually works (the math behind the frustum)
- How homogeneous coordinates let you do translation as a matrix multiply
- How a view/camera matrix is built from forward, right, and up vectors
- How to parse a basic `.obj` file without a library
- How to clip and discard vertices that fall outside the screen

Spent a fair amount of time debugging the projection matrix — specifically the `m22` element where I originally had `(FAR + NEAR) / (NEAR - NEAR)`, which caused a zero-division error. That kind of thing makes you read the derivation more carefully than any tutorial would.

---

## Limitations

- No lighting or shading — pure wireframe only
- No backface culling, so you can see through the model
- No z-buffer, so face draw order is whatever NumPy gives you
- Clipping is very basic: vertices that go out of bounds just get zeroed out, which can cause visual glitches
- Performance is not great on dense meshes — CPU-bound by design, scales poorly with triangle count
- The camera has no roll control
- Only tested with a single `.obj` file (T-34 tank model)

---

## How to run

```bash
# Clone the repo
git clone https://github.com/your-username/3d_engin_in_python.git
cd 3d_engin_in_python

# Install dependencies
pip install pygame numpy

# Drop your .obj file into /resources and update the filename in main.py
# Then run
python main.py
```

Requires Python 3.8+. Tested on Windows.

---

## Why I built this

I wanted to understand what actually happens when a 3D point gets turned into a pixel on screen. Using Unity or PyOpenGL hides all of that. Writing it from scratch — even in Python, even slow — forced me to work through the math for real.

This is a learning project. The code isn't optimized and some parts are rough around the edges, but the pipeline works and I understand every line of it.
