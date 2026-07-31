# CAD Library

SOLIDWORKS models from my personal projects. Every part is provided as a **STEP** export, so you can use any CAD software to view the part, or you can view the render in a PDF.

**Portfolio:** [aidan27vt.github.io](https://aidan27vt.github.io/) ·
**Wind tunnel build log:** [aidan27vt.github.io/Wind_Tunnel](https://aidan27vt.github.io/Wind_Tunnel/)

---

## How this is organized

Each project folder contains the same two subfolders:

| Folder | Contents | Open it with |
|---|---|---|
| `step/` | STEP AP214 exports | SOLIDWORKS, Fusion, Onshape, FreeCAD, any viewer |
| `renders/` | Images of rendered parts & assemblies | A browser |

---

## Projects

### Wind tunnel — `wind-tunnel/`

Open-circuit subsonic tunnel with a smoke rake for flow visualization.
Target airspeed 5 m/s, 9:1 contraction ratio, 100 mm test section.

| Part | Status | Notes |
|---|---|---|
| Honeycomb | Printed | 5 mm cells |
| Settling chamber | Modeled | Houses honeycomb + screens |
| Contraction | Modeled |  5th Degree Curve |
| Smoke rake | Modeled | 9 ports |
| Test section | Not modeled | — |
| Diffuser | Not modeled | — |
| Fan / drive | Not modeled | — |

Full design reasoning and build log:
**[aidan27vt.github.io/Wind_Tunnel](https://aidan27vt.github.io/Wind_Tunnel/)**

## Conventions

- Units are **millimeters** unless a drawing says otherwise.
- Files are named for the part, not the revision — version history lives in git,
  so there is no `_v2_final` anywhere in here.
