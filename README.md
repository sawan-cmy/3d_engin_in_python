# 🎮 3D Software Renderer in Python

A real-time 3D software renderer built from scratch using **Python**, **Pygame**, and **NumPy** — no OpenGL, no GPU shaders, just pure math and matrix transformations.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame--CE-2.5+-green?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-orange?logo=numpy)

## ✨ Features

- **Perspective Projection** — Full 3D-to-2D perspective projection pipeline
- **Camera System** — Free-flying FPS-style camera with yaw/pitch controls
- **OBJ File Loader** — Load any Wavefront `.obj` 3D model (e.g., T-34 tank)
- **Wireframe Rendering** — Clean wireframe polygon rendering with colored faces
- **3D Transformations** — Translate, rotate (X/Y/Z), and scale any object
- **World & Local Axes** — Colored XYZ axis visualization (Red=X, Green=Y, Blue=Z)
- **Real-time FPS Counter** — Displayed in the window title bar

## 🏗️ Architecture

```
3d_engin_in_python/
├── main.py              # Entry point, game loop, OBJ loader
├── camera.py            # Camera class with movement & rotation
├── projection.py        # Perspective projection & screen mapping
├── object_id.py         # Object3D base class, Axes subclass
├── matrix_function.py   # Matrix math (translate, rotate, scale)
└── resources/
    └── t_34_obj.obj     # T-34 Tank 3D model
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/3d_engin_in_python.git
cd 3d_engin_in_python

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.\.venv\Scripts\activate

# Install dependencies
pip install pygame-ce numpy
```

### Run

```bash
python main.py
```

## 🎮 Controls

| Key | Action |
|-----|--------|
| `W` | Move forward |
| `S` | Move backward |
| `A` | Strafe left |
| `D` | Strafe right |
| `Q` | Move up |
| `E` | Move down |
| `←` `→` | Rotate camera (yaw) |
| `↑` `↓` | Rotate camera (pitch) |

## 🔧 How It Works

The rendering pipeline follows these steps:

1. **World Space** → Object vertices defined in local coordinates
2. **Camera Space** → Transform via camera's view matrix (translate + rotate)
3. **Clip Space** → Apply perspective projection matrix
4. **NDC** → Perspective divide (divide by w component)
5. **Screen Space** → Map normalized coordinates to pixel positions

### Projection Matrix

Uses a standard perspective projection matrix with configurable:
- **FOV**: 60° horizontal field of view
- **Near plane**: 0.1
- **Far plane**: 100

## 📸 Loading Custom Models

You can load any `.obj` file by modifying `create_objects()` in `main.py`:

```python
def create_objects(self):
    self.camera = Camera(self, [-5, 6, -55])
    self.projection = Projection(self)
    self.object = self.get_object_from_file('resources/your_model.obj')
    self.object.rotate_y(-math.pi / 4)
```

## 🙏 Credits

- Inspired by [Coder Space](https://www.youtube.com/watch?v=M_Hx0g5vFko) — *"Let's code 3D Engine in Python from Scratch"*
- T-34 tank model from [StanislavPetrovV/Software_3D_engine](https://github.com/StanislavPetrovV/Software_3D_engine)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
