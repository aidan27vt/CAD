# CAD Library

SOLIDWORKS models from my personal projects. Every part is provided in native format
and as a **STEP** export, so you don't need a SOLIDWORKS seat to open anything here.

**Portfolio:** [aidan27vt.github.io](https://aidan27vt.github.io/) ·
**Wind tunnel build log:** [aidan27vt.github.io/Wind_Tunnel](https://aidan27vt.github.io/Wind_Tunnel/)

---

## How this is organized

Each project folder contains the same five subfolders:

| Folder | Contents | Open it with |
|---|---|---|
| `native/` | `.SLDPRT` and `.SLDASM` source files | SOLIDWORKS |
| `step/` | STEP AP214 exports | Fusion, Onshape, FreeCAD, any viewer |
| `stl/` | Print-ready meshes | Any slicer |
| `drawings/` | Dimensioned drawings, PDF | A browser |
| `renders/` | Images used in the docs | A browser |

Assemblies were exported with **Pack and Go**, so external references resolve
as long as the folder structure is kept intact.

---

## Projects

### Wind tunnel — `wind-tunnel/`

Open-circuit subsonic tunnel with a smoke rake for flow visualization.
<!-- EDIT: confirm these against your actual build -->
Target airspeed [5 m/s], [9:1] contraction ratio, [100 mm] test section.

| Part | Status | Notes |
|---|---|---|
| Honeycomb | Printed | <!-- EDIT: cell size, L/D ratio --> [X mm cells, L/D = X] |
| Settling chamber | Modeled | Houses honeycomb + screens |
| Contraction | Modeled | <!-- EDIT: profile type --> [Profile] |
| Smoke rake | Modeled | <!-- EDIT: number of ports --> [X ports] |
| Test section | Not modeled | — |
| Diffuser | Not modeled | — |
| Fan / drive | Not modeled | — |

Full design reasoning and build log:
**[aidan27vt.github.io/Wind_Tunnel](https://aidan27vt.github.io/Wind_Tunnel/)**

<!-- EDIT: add a section like the above for each new project -->

---

## Conventions

- Units are **millimeters** unless a drawing says otherwise.
- Files are named for the part, not the revision — version history lives in git,
  so there is no `_v2_final` anywhere in here.
- Drawings follow [ASME Y14.5 / ISO] <!-- EDIT: pick whichever you actually use -->.

## Printing

<!-- EDIT: your printer, material, and any settings worth passing along -->
Printed on a [printer] in [material] at [layer height], [X]% infill.

---

Questions or want the files in another format — [email](mailto:you@example.com). <!-- EDIT -->
