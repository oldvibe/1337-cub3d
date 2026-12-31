# cub3D

**A textured first-person raycasting engine in C, inspired by Wolfenstein 3D.**

cub3D is a collaborative 42 Network graphics project. It reconstructs a perspective view of a two-dimensional map using raycasting, texture sampling, and MiniLibX window and event management.

## Features

- 1280 × 800 first-person viewport.
- DDA grid traversal for wall intersections.
- Direction-dependent XPM wall textures and configurable floor/ceiling RGB colors.
- Keyboard-controlled movement, strafing, rotation, wall collision, and configurable player spawn orientation.
- Text-based `.cub` map loading and validation.
- Allocation tracking and explicit graphics-resource cleanup.

## Build

Requirements: Linux with an X11 graphical session, a C compiler, GNU Make, X11/Xext development libraries and MiniLibX for Linux.

```sh
git clone https://github.com/oldvibe/1337-cub3d.git
cd 1337-cub3d
```

The current repository records `minilibx-linux/` as a Git link without a corresponding `.gitmodules` configuration. A fresh clone therefore needs a separately obtained compatible MiniLibX Linux source checkout at that directory. Build MiniLibX so the header and `libmlx.a` are available there.

```sh
make -C minilibx-linux
make
./cub3D maps/map.cub
```

The repository Makefile links against MiniLibX, Xext, X11, and libm. It provides standard `clean`, `fclean`, and `re` targets. Run the program from the project root so the supplied texture paths resolve.

## Controls

| Input | Action |
| --- | --- |
| W / S | Move forward / backward |
| A / D | Strafe left / right |
| Left / Right | Rotate the camera |
| Escape or window close | Exit |

## Map configuration

A map contains four directional texture paths, RGB floor and ceiling values, a wall-enclosed layout, and one player position. For example:

```text
NO ./textures/north.xpm
SO ./textures/south.xpm
WE ./textures/west.xpm
EA ./textures/east.xpm
F 5,50,252
C 120,120,120

111111
100001
10N001
100001
111111
```

Here `1` represents a wall, `0` walkable space, and `N` the player facing north. The orientation markers also include `S`, `E`, and `W`. Map fixtures and XPM assets are checked in under `maps/` and `textures/`.

## Rendering architecture

```mermaid
flowchart TD
    A[.cub file] --> B[Parser and map validation]
    B --> C[Game state and textures]
    C --> D[Ray initialization]
    D --> E[DDA traversal]
    E --> F[Wall distance and texture sampling]
    F --> G[Image buffer]
    G --> H[MiniLibX window]
    H --> I[Movement and rotation events]
    I --> D
```

| Directory | Role |
| --- | --- |
| `parsing/` | Configuration and grid parsing, texture and map validation |
| `raycasting/` | Ray construction, DDA, wall distance and drawing |
| `mouvement/` | Movement, camera rotation and keyboard hooks |
| `garbage_collector/` | Tracked memory allocation and cleanup |
| `utils/` | Common C utilities |
| `main.c` | Graphics setup, event loop, parsing and shutdown |

## Verification and limitations

The repository does not supply an automated test suite. On a configured graphical environment, run the supplied maps, move along wall boundaries, rotate the camera and check that the window closes cleanly. Then try a map with a missing texture, open boundary or invalid spawn marker to check rejection.

The program requires a working X11 session and the missing MiniLibX checkout noted above. This project implements a raycasting renderer, not a general-purpose 3D graphics engine. The minimap was listed as optional in the original project overview; it is not claimed as an implemented feature.

## Authors

- Yasyn Nait Edderhem
- Zainab Erossafi

Developed as part of the 42 Network curriculum.
