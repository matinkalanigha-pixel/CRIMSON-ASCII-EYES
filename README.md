# 🔴 CRIMSON ASCII EYES

### A Procedural 3D-Style Horror Eye Experience Built with Python

CRIMSON ASCII EYES is an experimental interactive horror graphics project built with **Python, NumPy, and Pygame**.

It transforms procedural eye rendering into a dark, animated ASCII experience. The eyes follow the mouse cursor, feature spherical shading and detailed iris textures, and can switch between human and reptilian appearances.

The project also includes an animated sinister grin, creating a distinctive horror-style face.

---

## 🎬 Preview

\<p align="center">   \<img src="assets/demo.gif" width="850" alt="CRIMSON ASCII EYES animated demonstration"> \</p>

*The animated preview demonstrates mouse tracking, eye transformations, and the animated horror grin.*

---

## ✨ Features

### 👁️ Procedural Eye Rendering

- Two independently rendered eyes.
- Smooth binocular mouse tracking.
- Independent eye convergence toward the cursor.
- Spherical surface mapping and 3D-style eye rotation.
- Detailed iris fibers, textures, and radial structures.
- Dark limbal rings and deep pupil shading.
- Corneal reflections and wet-surface highlights.
- Detailed sclera with branching red blood vessels.
- Dynamic lighting and ambient occlusion.
- Automatic blinking and subtle eye movements.

### 🐊 Human / Reptile Transformation

The project includes two eye appearances.

**Human Eye Mode**

- Round pupils.
- Detailed red iris.
- Natural-looking sclera.
- Branched blood vessels.
- Spherical corneal highlights.

**Reptile / Crocodile Eye Mode**

- Vertical slit pupils.
- Amber and copper iris coloration.
- Heavier reptilian eyelids.
- Scaled skin-like details around the eyelids.
- Different eye geometry and shading.

**How to transform:**

Right-click anywhere inside the application to switch between Human Eye Mode and Reptile Eye Mode.

Both eyes change appearance simultaneously.

### 😈 Animated Horror Grin

The two-eye version includes an animated horror-style grin.

- Wide crescent-shaped smile.
- Sharp, triangular teeth.
- Irregular tooth shapes and spacing.
- Deep, dark mouth interior.
- Animated jaw movement.
- Sinister facial appearance.

Press `G` to show or hide the animated grin.

### 🎨 ASCII Rendering

The visual output is generated through a custom ASCII rendering pipeline.

- Character-based image representation.
- Custom red and white color palette.
- Procedural textures.
- Dynamic lighting and shadows.
- Dark crimson horror atmosphere.

The graphics are generated programmatically rather than relying on pre-rendered eye images.

---

## 🖱️ Controls

| Input       | Action                                 |
| ----------- | -------------------------------------- |
| Move Mouse  | Eyes follow the cursor                 |
| Right Click | Switch between Human and Reptile modes |
| G           | Toggle the animated horror grin        |
| ESC         | Exit the application                   |

*The G key is available in the two-eye version.*

---

## 📂 Project Structure

```text
CRIMSON-ASCII-EYES/
│
├── twoeye-finished.py
├── eye-finish.py
├── requirements.txt
├── README.md
├── LICENSE
│
└── assets/
    ├── demo.gif
    ├── human-mode.png
    ├── reptile-mode.png
    └── devil-grin.png
```

### Available Versions

| File                 | Description                                                                          |
| -------------------- | ------------------------------------------------------------------------------------ |
| `twoeye-finished.py` | Two-eye version with binocular tracking, reptile mode, and animated horror grin      |
| `eye-finish.py`      | Single-eye version with spherical 3D-style movement and human/reptile transformation |

The two-eye version is the main recommended experience.

---

## ⚙️ Requirements

- Python 3
- NumPy
- Pygame

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/CRIMSON-ASCII-EYES.git
```

Enter the project directory:

```bash
cd CRIMSON-ASCII-EYES
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install numpy pygame
```

Alternatively, install from `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

---

## ▶️ Run the Project

### Two-Eye Version

```bash
python3 twoeye-finished.py
```

### Single-Eye Version

```bash
python3 eye-finish.py
```

---

## 🛠️ Customization

You can experiment with the rendering configuration and visual parameters, including:

- Render resolution.
- ASCII character density.
- Eye geometry.
- Iris and pupil dimensions.
- Lighting direction and intensity.
- Blood vessel appearance.
- Blink timing.
- Mouse tracking sensitivity.
- Reptile eye appearance.
- Horror lighting and visual effects.

The rendering system is designed to be modified and experimented with.

---

## 🤝 Contributions, Forks & Modifications

Contributions and experimental modifications are welcome.

You are welcome to fork this project, experiment with the rendering engine, improve the eye geometry, create new visual effects, or introduce additional features.

**However, please preserve the original project attribution.**

If you use, modify, or redistribute this project, please:

1. Keep a reference to the original repository.
2. Mention the original version or release used as your starting point.
3. Clearly document your modifications.
4. Do not present the original work as an entirely independent project.
5. Keep the original source attribution in modified copies.

### Required Attribution Format for Modified Versions

When publishing a modified version, include something similar to this in your README or source-code header:

```text
Based on:
CRIMSON ASCII EYES

Original Repository:
https://github.com/matinkalanigha-pixel/CRIMSON-ASCII-EYES

Original Version:
v1.0.0

Modified By:
YOUR_NAME

Modifications:
Describe your changes here.
```

This helps preserve the project's development history and gives proper credit to its original source.

If you create an interesting improvement, consider submitting a Pull Request so it can be reviewed for inclusion in the main project.

---

## 📌 Project Notes

CRIMSON ASCII EYES is an experimental procedural graphics project.

Its 3D appearance is produced through mathematical spherical mapping, lighting, shading, and corneal reflections rather than a conventional 3D modeling engine.

Visual quality and performance may vary depending on hardware, display resolution, and rendering configuration.

---

## 👁️ Project Identity

**Project:** CRIMSON ASCII EYES
**Language:** Python
**Graphics:** NumPy + Pygame
**Style:** ASCII / Procedural Graphics / 3D-Style Horror
**Main Interaction:** Real-time Mouse Tracking

---

### Explore. Modify. Experiment. Give Credit.

